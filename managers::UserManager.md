### Status &#x1F7E1; 

## Description
* class for keeping track about the user (human player) of the game

## Attributes
* &#x1F534; `userInfo`
* &#x1F7E2; `activeClub` - the [Club](../wiki/core::Club) controlled by the user
* &#x1F7E2; `focusedClub` - the [Club](../wiki/core::Club) currently viewed by the user
* &#x1F7E2; `focusedTeam` - the [Team](../wiki/core::Team) currently viewed by the user (depends on `focusedClub`)
* &#x1F7E2; `focusedLeague` - the [League](../wiki/core::League) currently viewed by the user (depends on `focusedTeam`)
* &#x1F7E2; `focusedClubListeners` - hash set of UI components implementing [IFocusedCLubListener](../wiki/interface::IFocusedCLubListener) interface
* &#x1F7E2; `focusedTeamListeners` - hash set of UI components implementing [IFocusedTeamListener](../wiki/interface::IFocusedTeamListener) interface

## Methods
* &#x1F534; `getUserInfo`
* &#x1F7E2; `getActiveClub` / `setActiveClub` - lombok getter and setter for `activeClub`
* &#x1F7E2; `getFocusedClub` - lombok getter for `focusedClub`
* &#x1F7E2; `getFocusedTeam` - lombok getter for `focusedTeam`
* &#x1F7E2; `getFocusedLeague` - lombok getter for `focusedLeague`
* &#x1F7E2; `registerFocusedClubListener` / `clearFocusedClubListeners` - manage `focusedClubListeners` set
* &#x1F7E2; `registerFocusedTeamListener` / `clearFocusedTeamListeners` - manage `focusedTeamListeners` set
* &#x1F7E2; `setFocusedClub` - change `focusedClub` and notify subscribed `focusedClubListeners`
* &#x1F7E2; `setFocusedTeam` - change `focusedTeam`, change `focusedLeague` accordingly and notify subscribed `focusedTeamListeners`
* &#x1F7E2; `reset` - cleans all focused items
* &#x1F7E2; `userManagesTeam` - true if given teamId belongs to team associated with current `activeClub`

## TODOs
* &#x1F534; implement some user-related info