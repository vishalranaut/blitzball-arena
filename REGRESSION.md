# blitzball-arena regression checks

See [README.md](./README.md) for project context. Use a local test environment and disposable data. These manual scenarios describe expected behavior. Record any mismatch with the revision and the smallest input that reproduces it.

## Goal accounting

Drive the ball across the goal line once. Wait through the reset and check for one point on the scoring side with no second increment.

## Pause during play

Pause a moving ball away from the walls. Wait two seconds and compare the ball position and score before resuming play.

## Wall contact

Aim the ball at a side wall outside the goal opening. Expect the horizontal velocity to reverse and the score to remain unchanged.

## Temporary power effects

Collect a speed pickup and compare movement over equal time intervals before, during and after the effect. Expect a return to normal speed after expiry.

## Fullscreen transitions

Enter fullscreen mid-match and exit with Escape. Check the score, canvas proportions and the next movement input after returning.
