## Player
| **Responsibilities** | **Collaborators** |
| ---------------- | ------------- |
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
| Stores photo of QR Code object/location | Photo |
| Provides access to QR Codes scanned by other players |  |

## Scoreboard
|Responsibilities | Collaborators|
|-----------------|--------------|
| Displays Player username, associated score and rank | Player Profile |
| Ranks player's highest scoring QR Codes | QR Code |

## Wallet
| Responsibilities | Collaborators |
|-----------------|---------------|
| Displays all scanned QR codes | QR Code, Player Profile |
| Stores Photo of QR Code Object/Location | Camera |
| Displays unique name for each QR code |  |

## QR Code
| Responsibilities | Collaborators |
|------------------|---------------|
| Represent the QR Code with a unique human readable name, visual description and score |  |
| Store Player comments |  |
| Stores and allows access to list of players that have scanned code so far |  |

## Map
|Responsibilities | Collaborators|
|-----------------|--------------|
| Represents a map of Locations of QR Codes | Location |
| Enables Players to find nearby QR Codes | QR Codes |

## Location
|Responsibilities | Collaborators|
|-----------------|--------------|
| Represents Location of QR Codes | QR Code |
| Provides Location data to Map | Map |
| Prompts player for permission | Player |

## Photo
|Responsibilities | Collaborators|
|-----------------|--------------|
| Provides physical representation of QR Code | Player Profile |
|  | Camera |

## Camera
|Responsibilities | Collaborators|
|-----------------|--------------|
| Represents the Device Camera | Device |
| Scans QR Code | QR Code |
| Takes Photo of QR Code Object/Location | Photo |
| Prompts player for permission | Player |

## Device
|Responsibilities | Collaborators|
|-----------------|--------------|
| Allows Player interaction | Player |
| Represents the Device |  |