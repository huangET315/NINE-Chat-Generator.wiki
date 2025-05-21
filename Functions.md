This page includes detail document of every function you could use in the script section, for tutorial of how to use function or the script section, see [Tutorial](Tutorial) page

All functions were divided into three categories: [Message](Message), [Setting](Setting), [Control](Control).

- [Message](#Message)
    - [speak](#speak)
    - [system](#system)
    - [emote](#emote)
- [Setting](#Setting)
    - [setPOV](#setPOV)
- [Control](#Control)
    - [wait](#wait)

----

# Message
## speak
Let a speaker say something in chat 
 
### Syntax:
> speak(speakerIndex, content, typingSeconds)  

### Paraments:
| Parament | Type | Note |
| -------- | ------- | ------- |
| `speakerIndex` | `integer` | The index of the speaker. |
| `content` | `string` | The thing they are going to say. If is an empty string, the message will not be send but they still type. |
| `typingSeconds` | `number` | The time took them to type the content. if set to `0` they will instanly send the message. |

### Examples:
> speak(3, "Hello there", 1)  
> speak(2, "", 5)  
> speak(4, "Hi", 0)  

----

## system
Show a system message in chat

### Syntax:
> system(content)

### Paraments:
| Parament | Type | Note |
| -------- | ------- | ------- |
| `content` | `string` | The content of system message |

### Examples:
> system('"Zero" removed "NEON" from "Casual Chat"')  
> system('"NEON" added "NEON" into "Casual Chat"')  

----

## emote
Let a speaker send an emote in chat

### Syntax
> emote(speakerIndex, emoteIndex)

### Paraments
| Parament | Type | Note |
| -------- | ------- | ------- |
| `speakerIndex` | `integer` | The index of the speaker. |
| `emoteIndex` | `integer` | The index of the emote. |

### Examples:
> emote(0, 1)

----

# Setting

## setPOV
Set a speaker as POV in this chat so their message will appear from the right

### Syntax:
> setPOV(speakerIndex)  

### Paraments:
| Parament | Type | Note |
| -------- | ------- | ------- |
| `speakerIndex` | `number` | The speaker's index you wish to be the POV, can only set one speaker as POV during the setting |

### Example:
> setPOV(0)

----

# Control

## wait
Wait a few second before next line of script

### Syntax:
> wait(seconds)

### Paraments:
| Parament | Type | Note |
| -------- | ------- | ------- |
| `seconds` | `number` | The time to wait in second |

### Examples:
> wait(2)  
> wait(1.5)