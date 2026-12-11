Safe Path TCS CodeVita
import sys

def solve_safe_path():
    raw_tokens = sys.stdin.read().split()
    tok_pos = 0

    row_total = int(raw_tokens[tok_pos]); tok_pos += 1
    col_total = int(raw_tokens[tok_pos]); tok_pos += 1
    cell_total = row_total * col_total

    cell_chars = []
    while len(cell_chars) < cell_total:
        cell_chars.extend(raw_tokens[tok_pos])
        tok_pos += 1

    step_total = int(raw_tokens[tok_pos]); tok_pos += 1
    zone_total = int(raw_tokens[tok_pos]); tok_pos += 1

    cover_count = [[0] * cell_total for _ in range(step_total + 2)]

    for _ in range(zone_total):
        act_time = int(raw_tokens[tok_pos]); tok_pos += 1
        top_r = int(raw_tokens[tok_pos]) - 1
        left_c = int(raw_tokens[tok_pos + 1]) - 1
        bot_r = int(raw_tokens[tok_pos + 2]) - 1
        right_c = int(raw_tokens[tok_pos + 3]) - 1
        tok_pos += 4

        zone_area = (bot_r - top_r + 1) * (right_c - left_c + 1)
        live_steps = [act_time]
        if zone_area > 4:
            live_steps.append(act_time + 1)

        for live_step in live_steps:
            if live_step < 1 or live_step > step_total:
                continue
            count_row = cover_count[live_step]
            for rr in range(top_r, bot_r + 1):
                base_idx = rr * col_total
                for cc in range(left_c, right_c + 1):
                    count_row[base_idx + cc] += 1

    if step_total > cell_total:
        print("Impossible", end="")
        return

    near_cells = [[] for _ in range(cell_total)]
    for rr in range(row_total):
        for cc in range(col_total):
            here_idx = rr * col_total + cc
            if rr > 0:
                near_cells[here_idx].append(here_idx - col_total)
            if rr < row_total - 1:
                near_cells[here_idx].append(here_idx + col_total)
            if cc > 0:
                near_cells[here_idx].append(here_idx - 1)
            if cc < col_total - 1:
                near_cells[here_idx].append(here_idx + 1)

    can_finish = [[False] * cell_total for _ in range(step_total + 2)]
    for cell_idx in range(cell_total):
        can_finish[step_total][cell_idx] = cover_count[step_total][cell_idx] < 2
    for step_now in range(step_total - 1, 0, -1):
        later_row = can_finish[step_now + 1]
        this_row = can_finish[step_now]
        count_row = cover_count[step_now]
        for cell_idx in range(cell_total):
            if count_row[cell_idx] < 2:
                for nb_idx in near_cells[cell_idx]:
                    if later_row[nb_idx]:
                        this_row[cell_idx] = True
                        break

    seen_cell = [False] * cell_total
    trail_cells = []
    path_info = [0, None]

    def walk_from(cur_idx, step_now):
        if step_now == step_total:
            path_info[0] += 1
            if path_info[0] == 1:
                path_info[1] = trail_cells[:]
            return
        later_row = can_finish[step_now + 1]
        for nb_idx in near_cells[cur_idx]:
            if not seen_cell[nb_idx] and later_row[nb_idx]:
                seen_cell[nb_idx] = True
                trail_cells.append(nb_idx)
                walk_from(nb_idx, step_now + 1)
                trail_cells.pop()
                seen_cell[nb_idx] = False
                if path_info[0] >= 2:
                    return

    for start_idx in range(cell_total):
        if can_finish[1][start_idx]:
            seen_cell[start_idx] = True
            trail_cells.append(start_idx)
            walk_from(start_idx, 1)
            trail_cells.pop()
            seen_cell[start_idx] = False
            if path_info[0] >= 2:
                break

    if path_info[0] == 1:
        print("".join(cell_chars[idx] for idx in path_info[1]), end="")
    else:
        print("Impossible", end="")

solve_safe_path()
