import sys


def main():
    data = sys.stdin.read().split()
    if not data:
        sys.stdout.write("\n")
        return

    n = int(data[0])
    m = len(data)

    U = [None] * (n + 2)
    P = [None] * (n + 2)
    ulen = plen = 0
    ubase = pbase = 0
    hist = []
    stamp = 0
    i = 1

    for _ in range(n):
        if i >= m:
            break
        op = data[i]
        i += 1

        if op == "UNDO":
            if hist:
                ulen, plen, ubase, pbase, arr, idx, old = hist.pop()
                if arr is not None:
                    arr[idx] = old

        elif op == "PRINT":
            c = data[i]
            i += 1

            if c == '#':
                hist.append((ulen, plen, ubase, pbase, None, 0, None))
                ubase = ulen
                pbase = plen

            elif c == '~':
                if ulen > ubase:
                    hist.append((ulen, plen, ubase, pbase, None, 0, None))
                    ulen -= 1

            else:
                top = ulen
                if c.isupper() and ulen > ubase:
                    top = ulen - 1
                hist.append((ulen, plen, ubase, pbase, U, top, U[top]))
                stamp += 1
                U[top] = (stamp, c)
                ulen = top + 1

        elif op == "BACKSPACE":
            if ulen > ubase:
                hist.append((ulen, plen, ubase, pbase, None, 0, None))
                ulen -= 1

        elif op == "LOCK":
            has_u = ulen > ubase
            has_p = plen > pbase
            if not has_u and not has_p:
                continue
            if has_u and (not has_p or U[ulen - 1][0] > P[plen - 1][0]):
                hist.append((ulen, plen, ubase, pbase, P, plen, P[plen]))
                P[plen] = U[ulen - 1]
                plen += 1
                ulen -= 1
            else:
                hist.append((ulen, plen, ubase, pbase, U, ulen, U[ulen]))
                U[ulen] = P[plen - 1]
                ulen += 1
                plen -= 1

        elif op == "ERASE":
            k = int(data[i])
            i += 1
            avail = ulen - ubase
            if avail > 0:
                hist.append((ulen, plen, ubase, pbase, None, 0, None))
                ulen -= min(k, avail)

    result = sorted(U[:ulen] + P[:plen])
    sys.stdout.write(''.join(ch for _, ch in result) + "\n")


main()
