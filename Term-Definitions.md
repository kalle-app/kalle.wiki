# General Terms
| Term | Description |
| - | - |
| Appointment Suggestion | Created by the *Invitee*, by opening the scheduling link and selecting one of the available timeslots. |
| Appointment | An *Appointment Suggestion* that was accepted by the *Calendar Owner*. |
| Calendar Owner | Registered user that uses Kalle to invite people (aka to use Kalle to send a link to get *Appointment Suggestions* from *Invitees*) |
| Connected Calendar | An external calendar, connected via CalDav / GCal / O365 / ... |
| External Event | An interval in the *Unified Calendar*, during which the calendar owner isn't available for appointment booking. |
| Meeting | Created by a *Calendar Owner* when they want to schedule an appointment with someone. Can be understood as "the desire to speak about some topic". Kalle is used to help to find an *Appointment* for a *Meeting* |
| Integrated Calendar | The Kalle-hosted calendar used for blocking slots |
| Invitee | Invited by the *Calendar Owner* to schedule an appointment with them. |
| Target Calendar | The *Connected Calendars* where *Appointments* are inserted. |
| Time Slot | An time period (its duration, e.g. 30 min. is defined by the calendar owner) in which the calendar owner is available and that can be picked from an *invitee* to create as *appointment suggestion*. |
| Unified Calendar | The combination of all *Connected Calendars* and the *Integrated Calendar*. |

# Example of finding an Appointment
Alice wants to meet with Bob to talk about Goldfishes. For this purpose, she creates a *Meeting* in Kalle with the topic "Goldfish Update". She sends Bob the link to this *meeting* (kalle.app/alice/goldfish-updates).

Bob opens the link and gets a lot of *time slots* displayed in wich Alice is available. He chooses one of them. With this he creates an *Appointment Suggestion*.

Alice receives an e-mail: "Bob has chosen an appointment". She clicks on "Confirm". This turns the *Appointment Suggestion* into an *Appointment* for the *meeting* called "Goldfish Update".