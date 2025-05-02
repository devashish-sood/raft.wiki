# 3/27/2025

* ~~Currently implementing a dynamic dispatch-y design that doesn't make much sense. Each Replica type handles gets and puts differently. The handlers for such messages shouldn't be generic.~~ (handled 3/28/2025)
* ~~Consider adding pre-commit hooks for prettier.~~

# 4/2/2025

* ~~There is some nuance with repeated vote availability. Specifically, if a follower voted for a candidate but for some reason the candidate restarted the election. The follower still has votedFor set to the candidate. How do you decide whether it's okay to give your vote again? Some invariants probably exist because of term and log checks that may have happened by this point.~~

* ~~Listeners should be setup within the run{replica_type} function and destroyed before the promise returns the converted replica. This is only fixed for the follower case so far.(4/8/2025) Now fixed for candidates and followers.~~

* ~~This is a more general fix, but clearly I'm not giving elections enough time to run.~~

# 4/8/2025

* ~~Actually send vote requests when beginning to run a candidate, lol. Clearly responsible (at least partly), to elections not running as of rn~~

# 4/29/2025

~~Two edge cases currently -~~
* ~~Correctly handle difference between gets for messages that have not yet been applied vs gets for kv pairs that were never put. Involves keeping a set of all put keys probably~~
* ~~Some sessions see two leaders being elected by the end. Why?~~


# 5/1/2025
* ~~Improve latency for puts (send them immediately on enough acks, instead of waiting for the commit index to get updated tbh). I'm stupid p2~~
* Probably should implement the 'only commit current term' behavior
* 

