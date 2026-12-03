# GoHighLevel AI Follow Up: Does It Run on Its Own, Why Do Follow-Ups Get Skipped, and When Is CloseBot Worth Adding? (Triggers, 5-Message Limits, Working Hours)

GoHighLevel's AI follow-up runs on its own once you enable it in Labs. It covers three situations, allows up to five messages per situation, and schedules each one in minutes, hours or days. What it does not do is start the conversation, and that gap explains most of the "my follow-up never fired" complaints.

CloseBot is the layer that fills it. It is a conversation AI built only for HighLevel and HubSpot, connected through a native integration rather than a Zapier bridge, and it offers a free plan plus a 7-day trial on paid plans. What follows is what the native tool actually covers, the four cases where it silently refuses to send, the two working-hours settings that get mixed up, and the point at which a third-party layer earns its cost.

> **Short version:** already on HighLevel and just want nudges on dead conversations? Enable Auto Follow-Up in Labs and configure the three scenarios. Need an agent that opens conversations from CRM events across client accounts, with white-label and re-billing? That is CloseBot's territory.
>
> 👉 [Start on CloseBot's free plan and connect it to HighLevel](https://app.closebot.com/a?fpr=li87)

## CloseBot plans at a glance

CloseBot's site lists three tiers: Free, Business and Agency. The split is not about features so much as about who is paying whom. Business is for a single operation running its own follow-up. Agency is for reselling the thing, and the differences show up in white-labeling, seats, message volume and how per-message cost is handled.

| Plan | Who it fits | What stands out | Per-message billing | Price |
| --- | --- | --- | --- | --- |
| **Free** | Testing conversation quality before spending anything | Core agent setup, limited AI replies | None | $0 |
| **Business** | One business or a small agency running a handful of clients | 15+ templates, no per-message surcharge inside your limit | Included in the plan price, with wallet-based overage protection if you go past it | Listed on the subscription page |
| **Agency** | Agencies reselling AI to clients | White-label client portal, unlimited team seats, unlimited training uploads, up to 100k AI replies, 50+ extra templates, 24/7 human support, re-bill all costs | Flat $0.012 per message, re-billable to clients | Listed on the subscription page |

Two commercial facts worth knowing before you commit. CloseBot states plainly that **there are no refunds**, and pairs that with a free plan and a 7-day trial of any paid plan before billing starts. The trial is your decision window, so use it on a real conversation rather than a demo. Second, the $0.012 per-message rate applies to the Agency tier and is designed to be marked up and re-billed; Business plans do not carry a per-message charge until you exceed the included volume.

👉 [Compare the Business and Agency plans on CloseBot's subscription page](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

## Two different products both called "AI follow-up"

HighLevel's own documentation separates them in one line: outbound triggers initiate the SMS conversation, and Auto Follow-Up controls subsequent outreach using its own configured settings. That sentence is the whole distinction, and it is the one most articles skip.

**Auto Follow-Up** is the in-conversation layer. The bot notices a contact stopped replying, said they were busy, or asked to be contacted later, then schedules messages. You configure it under Bot Goals → Actions, and it is also available inside the Flow-Based Builder for supported actions.

**Outbound Conversation AI Agents** are the proactive layer. A CRM event fires, the agent sends the first SMS, and Auto Follow-Up picks up from there. If you have ever set up a five-message sequence and watched it never fire on a fresh lead, this is why: nothing had started the conversation for the follow-up to attach to.

## Configuring the three scenarios

Auto Follow-Up recognises exactly three situations, and each one gets its own toggle, its own sequence list and its own delays.

1. **Contact stopped responding.** The default case. No reply after your configured window.
2. **Contact marked as busy.** "I'm driving," "in a meeting," "can we talk later."
3. **Contact requested a follow-up.** A specific time was named.

Each scenario accepts up to five sequences. Every sequence has a delay you set in minutes, hours or days, and each one can do one of three things: let the AI write the message from conversation context, send a fixed custom message you typed, or trigger an existing workflow.

The third scenario has a behaviour worth knowing. Its **first sequence is pre-filled to match what the contact asked for**. The documentation's own example: a contact says "Can you follow up in 10 minutes? I'm driving," and the bot schedules ten minutes out rather than dumping the message into the generic busy bucket. Get that right and the follow-up reads like someone was listening.

For delays, the changelog uses 5 minutes then 15 minutes as an illustration. That is an official example, not a tested benchmark, and it is aggressive for most sales conversations. The same changelog warns to use realistic intervals to avoid annoying people or getting flagged as spam.

Once the contact replies, the schedule resets and remaining messages stop. If a contact has a preferred language set on their record, scheduled follow-ups go out in that language with no extra configuration.

Inside the Flow-Based Builder the options narrow slightly. A contact who stops replying mid-flow can trigger AI Capture Information, AI Message, Custom Message, Book Appointment or Continue Conversation. A contact who is busy or asked for a later time gets the same list minus Custom Message. The upside is that the conversation resumes in the same flow with its context intact, so you do not need a separate re-engagement workflow.

## The four cases where it refuses to send

This is the part that makes people think the feature is broken. Before sending, the system evaluates the conversation context and cancels or skips the scheduled message if follow-up no longer makes sense. No setting enables or disables this; it runs by default.

The documented conditions are:

- The contact is **disqualified**, for example outside your service area.
- They show **disinterest or opt out**: "Not interested," "Stop texting me."
- They respond with **anger or frustration**: "Leave me alone," "This is spam."
- They close the conversation **softly**: "Thanks for the chat," "Let me know if you need anything else."

A bot that is switched to inactive sends nothing at all. And one explicit warning from the docs: do not trigger another bot through a workflow, because it breaks the follow-up logic.

## Two working-hours settings that are not the same

There are two independent schedules, and configuring one does nothing for the other.

**Follow-Up Working Hours** governs follow-up messages only. It does not touch the main conversation. You choose between Contact Timezone and Business Timezone, and when the contact's timezone cannot be determined the system falls back to business timezone. Turn the toggle off and follow-ups send around the clock.

**Outbound Working Hours** governs the first message an outbound agent sends. It lives under Deploy → Outbound → Working hours. A lead submits a form at 2 AM, the first message waits and goes out at 9 AM when the window opens.

One behaviour to plan around: messages held for working hours are **not discarded** when another qualifying trigger fires. Multiple pending outreaches can land at the same opening. A contact who submitted a form, got tagged and then booked something may receive three separate first messages in the same minute.

## The nine outbound triggers, and three hard limits

Outbound agents start conversations from these events:

| Trigger | Fires when |
| --- | --- |
| Form submitted | A contact submits a form |
| Facebook or Instagram lead form | A connected lead form is submitted |
| Google lead form | A Google lead form is submitted |
| TikTok lead form | A TikTok Instant Form is submitted |
| Contact created | A new contact record is created |
| Contact tag added | A specified tag is applied |
| Appointment booked or confirmed | An appointment reaches a selected state |
| Opportunity created or moved | An opportunity is created or changes stage |
| Missed call | An inbound call goes unanswered |

Three rules shape how these behave. **One trigger of each type per agent**, though you can enable several different types at once. **Multiple triggers mean multiple outreaches** to the same contact, each one starting its own conversation, including those delayed by working hours. And **removing a tag does not fire** the tag-added trigger, which trips people up when they test by toggling a tag off and on.

Filters go deeper than the table suggests. Opportunity triggers can be narrowed by event, pipeline, stage and status. Tag triggers let you pick the exact tags. Every trigger has its own enable switch, so you can pause one without deleting the configuration.

## Activation, compliance and the bits that surprise people

Outbound does not switch on by itself. The feature lives in Settings → Labs under "Conversation AI | Outbound AI Agents," and that same switch also turns on AI Campaigns on the Contacts page. Activation then requires four things: a valid SMS sending number, a completed SMS compliance confirmation, an outbound opening message, and the agent's Mode set to Auto-Pilot.

Native outbound triggers are **SMS only**. That is a separate mechanism from dynamic channel switching, which belongs to Auto Follow-Up: Live Chat going quiet with a phone number on file moves to SMS, and Facebook, Instagram or WhatsApp conversations with no response inside 24 hours move to SMS as well. That setting is optional and can be turned off.

Three more constraints that matter before you buy anything:

- The **first outbound message always carries an AI disclaimer**, with presentation options in Outbound settings.
- Contacts with **Do Not Disturb** enabled are skipped entirely.
- Once an agent reaches a contact through a trigger, **that agent is assigned to the contact** and handles the rest of the conversation.

Opening messages come in two modes: AI-generated from your instructions and trigger context, or a fixed static message. The documentation offers a usable prompt example for a missed appointment: introduce yourself as the scheduling assistant, acknowledge the missed appointment without making the customer feel guilty, and ask whether they would like to reschedule. CRM-aware opening messages, which pull in opportunity value, stage, notes and appointments, are marked as Preview and listed as Coming Soon. Do not plan around them yet.

## Reading the dashboard without fooling yourself

The Outbound view under AI Agents → Conversation AI → Dashboard splits inbound and outbound, and tracks unique contacts, total messages, average messages per contact, contacts over time, contacts by trigger type, and per-conversation detail with AI summaries and thumbs up or down.

The reporting note is where people misjudge results. **Follow-up messages count toward total messages, but the trigger-type breakdown only counts the first outreach of each conversation.** A trigger that generates heavy follow-up activity will look smaller in the breakdown than it actually is. Judge trigger performance on conversation count, and judge agent performance on total messages.

## What CloseBot adds that the native tool doesn't

The native stack is decent at continuing a conversation and thin at everything around it. CloseBot's own positioning is narrow: conversation AI only, no CRM, no funnel builder, connected natively to HighLevel and HubSpot. For agencies that means the white-label client portal, unlimited seats, unlimited training uploads and the ability to re-bill every cost, including the $0.012 per-message rate, under their own brand.

The practical decision comes down to volume and ownership. If you run one business and the three native scenarios cover your follow-up, HighLevel's built-in tool costs you nothing extra and the Labs toggle is a five-minute job. If you are running this across client sub-accounts and need the AI to be yours to brand and yours to bill, the native tool cannot do that at any configuration.

👉 [Set up CloseBot against your HighLevel sub-accounts](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

## FAQ

**Do I need to build a workflow for follow-ups?**
No. The changelog is explicit that everything is configured inside the agent with no workflows to build or maintain. Triggering a workflow from a follow-up sequence is optional, and triggering another bot that way breaks the logic.

**Can one contact receive several outbound messages?**
Yes. Each trigger that fires starts its own outreach, including messages held back by working hours. If a form submission and a tag addition both hit the same person, expect two conversations.

**Why didn't my follow-up send right away?**
Check four things in order: whether the message is waiting for the next working-hours window, whether outbound is actually activated with a sending number and compliance confirmation, whether the trigger conditions were met, and whether the contact has DND enabled. If all four are clean, the context evaluation likely suppressed it.

**Does CloseBot replace HighLevel?**
No. It connects to HighLevel through a native integration and runs the conversation layer on top. You keep HighLevel for the CRM, calendars and pipelines.

**What happens if I don't like it?**
CloseBot states there are no refunds. The free plan and the 7-day trial on paid plans exist precisely so you can decide before being billed.

## How to choose

Run one business and only need nudges on conversations that went quiet? Turn on Auto Follow-Up in Labs, set the three scenarios with sane delays, and skip the paid layer entirely.

Need the agent to open conversations from missed calls, form fills or stage changes, and you are doing that for clients under your own brand? Go to CloseBot, start on the free plan, and use the 7-day trial to run one real client conversation end to end before the first charge.

Two things to confirm before you pay: whether the per-message cost on the Agency tier fits your expected volume after mark-up, and whether your HighLevel sub-accounts are already connected, since setup time scales with the number of clients you onboard at once.
