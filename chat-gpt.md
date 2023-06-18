when green flag clicked
set [score v] to [0]
set [turn v] to [1]

when this sprite clicked
if <not <(score) = [16]> and <(turn) = [1]>> then
    go to [mouse-pointer v]
    if <touching [cell v]?> then
        if <color of [cell v]> = [white] then
            set [color v] to [red]
            change [score v] by [1]
            set [turn v] to [2]
    end
else if <not <(score) = [16]> and <(turn) = [2]>> then
    go to [mouse-pointer v]
    if <touching [cell v]?> then
        if <color of [cell v]> = [white] then
            set [color v] to [blue]
            change [score v] by [1]
            set [turn v] to [1]
    end

when green flag clicked
forever
    if <(score) = [16]> then
        if <(turn) = [1]> then
            say [Red Team Wins!] for (2) seconds
        else
            say [Blue Team Wins!] for (2) seconds
        end
        stop [all v]
    end

