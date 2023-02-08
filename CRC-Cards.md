## Player
| Responsibilities | Collaborators |
| ---------------- | ------------- |
| Represents the player | System |
| Player interacts with application system on device | Device |
| Interacts with own profile | Player Profile |
| Can view, add or delete QR Codes | QR Codes |
| Uses Location to find QR Codes | Location |
| Can access Scoreboard to view other players scores and ranking | Scoreboard |
| Allows or denies storing of Location |  |
| Can view other player profiles |  |
## Player Profile
| Responsibilities | Collaborators |
|------------------|---------------|
| Displays players username, contact information | Player |
| Reads device information for log in user | Device |
| Display estimated ranking of Player and relative ranking of highest scoring QR Code | QR Code |
| Displays all scanned scanned QR Codes, total score, highest and lowest scoring QR Code, and total number of QR Codes scanned | Scoreboard |
| Provides access to QR Codes scanned by other players |  |
| Stores photo of QR Code object/location | Photo |
## Searching
## Location
## Scoring
## Privacy
## Owner