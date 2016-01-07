1/5/2016

Debugging errors
Logging in without showing matches throws error- innerHTML issue - nbd for now
Issue that would not display any matches if user had no other users in "shown" - Fixed
Something wrong with regUsersShown, shown, that prevents new matches from being pulled
Errors could be resolved by setting up this info on server as soon as registered

1/7/2016

Fixed error with regUsersShown, if no registered users had been shown to the user, null error - Rewrote this part with proper Firebase API use instead of converting everything to JSON objects - Check for empty (use numChildren()'s null return instead of manually checking?) - Fixed

Pictures not showing up for registered users- Fixed by fetching image url

