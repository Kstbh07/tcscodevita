#include <bits/stdc++.h>
using namespace std;

struct Tunnel { int dest, travelTime, oxyCost, collapseIdx; };

int main() {
    int chamberCount, tunnelCount, tankCap, workerCount;
    if (!(cin >> chamberCount >> tunnelCount >> tankCap >> workerCount)) return 0;

    vector<array<int,4>> tunnelList(tunnelCount);
    for (auto &inRow : tunnelList) cin >> inRow[0] >> inRow[1] >> inRow[2] >> inRow[3];

    vector<int> workerFlag(chamberCount + 1, 0);
    for (int wi = 0; wi < workerCount; wi++) {
        int workerRoom; cin >> workerRoom;
        workerFlag[workerRoom] = 1 << wi;
    }

    int stationCount = 0; cin >> stationCount;
    vector<char> isStation(chamberCount + 1, 0);
    for (int si = 0; si < stationCount; si++) {
        int stationRoom; cin >> stationRoom;
        isStation[stationRoom] = 1;
    }

    int collapseCount = 0; cin >> collapseCount;
    map<pair<int,int>,int> collapseMap;
    for (int ci = 0; ci < collapseCount; ci++) {
        int endA, endB; cin >> endA >> endB;
        collapseMap[{min(endA, endB), max(endA, endB)}] = ci;
    }

    int startRoom, exitRoom; cin >> startRoom >> exitRoom;

    vector<vector<Tunnel>> graph(chamberCount + 1);
    for (auto &edgeRow : tunnelList) {
        auto found = collapseMap.find({min(edgeRow[0], edgeRow[1]), max(edgeRow[0], edgeRow[1])});
        int tag = (found == collapseMap.end()) ? -1 : found->second;
        graph[edgeRow[0]].push_back({edgeRow[1], edgeRow[2], edgeRow[3], tag});
        graph[edgeRow[1]].push_back({edgeRow[0], edgeRow[2], edgeRow[3], tag});
    }

    int workerStates = 1 << workerCount;
    int collapseStates = 1 << collapseCount;
    int oxyLevels = tankCap + 1;

    auto encode = [&](int room, int oxy, int saved, int broken) {
        return ((room * oxyLevels + oxy) * workerStates + saved) * collapseStates + broken;
    };

    vector<int> best((size_t)(chamberCount + 1) * oxyLevels * workerStates * collapseStates, INT_MAX);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> heap;

    int origin = encode(startRoom, tankCap, workerFlag[startRoom], 0);
    best[origin] = 0;
    heap.push({0, origin});
    int allSaved = workerStates - 1;

    while (!heap.empty()) {
        pair<int,int> topItem = heap.top(); heap.pop();
        int elapsed = topItem.first, code = topItem.second;
        if (elapsed > best[code]) continue;

        int curBroken = code % collapseStates;
        int rest = code / collapseStates;
        int curSaved = rest % workerStates;
        rest /= workerStates;
        int curOxy = rest % oxyLevels;
        int curRoom = rest / oxyLevels;

        if (curRoom == exitRoom && curSaved == allSaved) { cout << elapsed; return 0; }

        for (auto &tn : graph[curRoom]) {
            if (curOxy < tn.oxyCost) continue;
            if (tn.collapseIdx >= 0 && ((curBroken >> tn.collapseIdx) & 1)) continue;
            int nextBroken = (tn.collapseIdx >= 0) ? (curBroken | (1 << tn.collapseIdx)) : curBroken;
            int nextOxy = isStation[tn.dest] ? tankCap : curOxy - tn.oxyCost;
            int nextSaved = curSaved | workerFlag[tn.dest];
            int nextCode = encode(tn.dest, nextOxy, nextSaved, nextBroken);
            int nextTime = elapsed + tn.travelTime;
            if (nextTime < best[nextCode]) {
                best[nextCode] = nextTime;
                heap.push({nextTime, nextCode});
            }
        }
    }

    cout << -1;
    return 0;
}
