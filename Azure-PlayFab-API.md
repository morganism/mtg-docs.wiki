## PlayFab Operation Groups

<details>
<summary>Account Management</summary>

_Manage player accounts, including login, logout, password reset, and email verification._

* CreateAccount
* LoginWithEmailAddress
* AddUsernamePassword
* LinkAndroidDeviceID
* UnlinkAndroidDeviceID
* etc.
</details>
<details>
<summary>Authentication</summary>

_Authenticate players and generate tokens for secure communication between the client and server._
* GetEntityToken
* LoginWithAndroidDeviceID
* LoginWithCustomID
* LoginWithFacebook
* LoginWithSteam
* etc.
</details>
<details>
<summary>Characters</summary>

_Manage player characters, including creating, updating, and deleting character data._
* GetCharacterData
* GetCharacterInventory
* UpdateCharacterData
* UpdateCharacterStatistics
* etc.
</details>
<details>
<summary>Content</summary>

_Manage game content, including title data, player-generated content, and game assets._
* GetTitleData
* GetContentDownloadUrl
* GetContentList
* etc.
</details>
<details>
<summary>Custom Server Management</summary>

_Manage custom game servers hosted on external infrastructure, including creating, updating, and deleting game servers._
* ListVirtualMachineSummaries
* RequestGameServer
* etc.
</details>
<details>
<summary>Matchmaking</summary>

_Create and manage matchmaking sessions for multiplayer games._
StartGame
* CancelAllMatchmakingTicketsForPlayer
* etc.
</details>
<details>
<summary>Play Stream</summary>

_Manage player engagement data, including events, analytics, and segmentation._
* WriteEvents
* GetSegmentation
* etc.
</details>
<details>
<summary>Player Data Management</summary>

_Manage player data, including player statistics, leaderboard scores, and user-generated content._
* GetPlayerStatistics
* GetLeaderboardAroundPlayer
* etc
</details>
