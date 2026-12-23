# CIJ Insights Control

A control for Dynamics 365 **contact** and **lead** forms that shows everything Customer Insights - Journeys knows about a person's marketing engagement on one tab: what they received, opened, clicked and submitted, which events they registered for and attended, which segments they're in, and when it all happened.

It uses the same insights services as Microsoft's built-in Insights tab, so the numbers match, and adds a single overview, drill-down detail pages, message previews, event records, a lead's parent contact and multi-language support.

**[Download the latest managed solution](../../releases/latest)**: `CIJInsightsControl_<version>_managed.zip`

---

## What it shows

### Overview

The tab opens on an overview of the record's activity in the selected period.

- **Date range**: 7, 30 or 90 days, 12 or 24 months, or custom dates. Under the buttons: the period and the number of interactions in it. **Refresh** fetches everything again.
- **Engagement over time**: a stacked bar chart of opens, clicks, form submissions and visits, website visits and clicks, text messages and events.
  - Group by day, week or month, or **Auto** to pick one that suits the range.
  - Hover over a bar to see its counts by type.
  - Click a bar to list that period's interactions, filtered by type.
- **Engagement**: totals per type, with bars to compare them at a glance. Shades of one colour mark the same channel, for example light blue for email opened and dark blue for email link clicked.
- **Channel tiles**: one per channel, with the key figures for the period. Email and Forms always show; the others appear only when the record has activity in that channel.

  | Tile | Figures |
  |---|---|
  | Email | Sent emails, Delivered, Total opens, Clicks, Blocked, Open rate, Click rate |
  | Forms | Visits, Submissions |
  | Text message | Delivered, Clicks, Replies, Delivery issues |
  | Push notification | Sent, Opens, Clicks, Not sent |
  | Website | Visits, Clicks |
  | Events | Registered, Checked in, Waitlisted, Cancelled |
  | Subscriptions | Subscribed, Unsubscribed |
  | Custom channels | Delivered, Clicks, Delivery issues |
  | Voice conversations | Sent, Calls attempted |
  | Text conversations | Sent, Outcomes, Blocked |

  Every number is a link to the matching section of that channel's detail page. **View … insights** opens the whole page.
- **Segments**:
  - Which live segments the record belongs to, with each segment's member count and when it was last evaluated.
  - Search by name, or tick **Include segments they're not in** to see the rest.
  - Each segment name links to the segment.
- **Breakdown**: sortable tables of the period's activity, one tab each for:
  - **Messages**: sent, delivered, opened and clicked per email or text message, whether it's commercial or transactional, its purpose and topic, and a preview button.
  - **Journeys**: runs, deliveries, opens, clicks and delivery issues per journey.
  - **Forms**: visits and submissions per form.
  - **Links clicked**: each link, the message or page it was in, and the last click.
  - **Events**: registrations, check-ins, waitlists and cancellations per event.
  - **Pages visited**: visits per page and the last visit.
- **Activity**: every interaction, newest first.
  - Each row shows the time, a badge with one colour per channel, the interaction type and its details: the message, journey, form, link, page or event, each linking to its record. Messages also show a **Commercial** or **Transactional** tag and their purpose › topic.
  - Filter by channel or interaction type, or search the text.
  - Rows load 50 at a time with **Show more**.
  - **Export CSV** downloads the filtered list, including each message's type, purpose and topic. In regions that write decimals with a comma, the file uses semicolons so it opens correctly in Excel.

### Message previews

- **Email**: opens the email exactly as this person received it, with the subject, sender, time sent, whether it's commercial or transactional, its purpose and topic, and a link to the email record. The content is shown in a secure frame that can't run scripts.
- **Text message**: shows the message template filled in with the record's current details. Customer Insights - Journeys doesn't keep the personalised text it sent, so the preview highlights which parts came from the record, which are default values and which couldn't be filled.

### Detail pages

Each channel has a detail page laid out like Microsoft's built-in insights pages, including Email, Forms, Text message, Push notification, Website and forms, Custom channels, Voice conversations, Text conversations, Events and Subscriptions.

- **Summary**: sent, delivered, opened and clicked shown as bars, plus pie charts such as opens by email client and clicks by device type.
- **Sections**: for example delivered, opened, clicked, failed, blocked and marked as spam. Each section shows its figures and a table of the individual interactions, with links to the email, journey, form submission or record.
- **Show more** loads further rows.
- Hover over a rate (dotted underline) to see how it's worked out, with the numbers for the selected period. For example, *Click rate = Unique clicks ÷ Delivered: 1 ÷ 29 = 3.4%*. The open and click rates on the overview tiles explain theirs too.
- On the Email, Text message and Push notification pages, every table gets **Type** (commercial or transactional) and **Purpose / topic** columns next to the message.
- The Email page also has a **By type, purpose and topic** section: how many commercial and transactional emails were sent, and a table of emails, sent, delivered, opened, clicked and blocked for each purpose and topic.
- A breadcrumb leads back to the overview. Clicking a number on a tile opens the page scrolled to that section.

### Leads and their parent contact

When a lead has a **parent contact**, a bar under the header offers **Both** (the default), **This lead** or **Parent contact**, plus a link to open the contact. Each browser remembers the last choice.

With **Both** selected:
- The overview, tiles and chart combine both records' interactions. Rows from the contact carry a grey *Parent contact* tag, and the CSV export has a Record column.
- Detail page figures are combined into one row:
  - Counts are added together.
  - Rates are recalculated from what they're out of (delivery rate from sent, open and click rates from delivered), so they match what the service would give for both records at once.
  - Each figure shows the lead and contact split underneath.
- Detail page tables are merged, newest first, with a Record column.
- Segments list membership for both records, each tagged.
- Previews and form submissions use whichever record actually received the message or submitted the form.

### Commercial or transactional, purpose and topic

Every email, text message and push notification shows whether it's **commercial** or **transactional** and the consent **purpose** and **topic** it's sent under, each linking to its record. This helps explain why a message was blocked for consent, or why someone who unsubscribed from a topic still received a transactional email.

- Commercial or transactional comes from the purpose's type (Commercial Communication or Transactional Communication), since that's what consent is checked against. If a message has no purpose, its own message designation is used.
- These are the message's **current** settings. The interaction data (what Microsoft's insights pages and the Fabric export use) doesn't include the purpose or topic a message was sent with, so if a message's purpose or topic was changed after it was sent, the control shows the new one.

### Events

Event activity often never reaches the interactions service, for example registrations made through a form or check-ins scanned at the door. So the control reads **event registrations** and **check-ins** directly from their records for the contact, the lead, or both. Registered, waitlisted, cancelled and checked-in entries feed:
- the Events tile
- the Events breakdown table
- the Event insights page
- the activity list

If the interactions service does report an event as well, it isn't counted twice.

### Languages and formats

- Text appears in each user's Dynamics language. English is included; more languages can be added.
- Dates and numbers follow the user's own format settings (Settings → Personalization → Formats).
- Labels and column names from Microsoft's insights services are requested in the user's language too.
- Right-to-left languages are laid out right to left.

### Speed

- Results from the insights services are reused for 5 minutes within the browser tab, so switching between the overview and detail pages is instant. **Refresh** always fetches fresh data.
- Segment membership is remembered in the browser until the segment is next evaluated, since membership can't change before then.
- On leads, the lead's own data starts loading while its parent contact is being looked up.

---

## Requirements

- Dynamics 365 **Customer Insights - Journeys** (real-time journeys) in the same environment.
- Users need the security roles they already use to see marketing insights: read access to journeys, emails, text messages, forms and form submissions, segments, and event registrations and check-ins.

## Install

### 1. Import the solution

1. Download `CIJInsightsControl_<version>_managed.zip` from [Releases](../../releases/latest).
2. In [Power Apps](https://make.powerapps.com), choose the environment, go to **Solutions** → **Import solution**, browse to the zip and import it.

### 2. Add a column for the control

The control sits on a **single line of text** column. It never reads or changes the column's value; the column just gives the control a place on the form. Create a new column for it, for example *Insights*, on the **contact** and/or **lead** table.

### 3. Add the column to the form

Open the contact or lead form in the form designer, ideally in a solution of your own, and add a tab for the control, for example *Insights (control)*.

![Add the column to the form and hide its label](images/install-1-add-column.png)

1. In **Table columns**, search for your column.
2. If it doesn't appear, untick **Show only unused table columns**.
3. Select the column.
4. Drag it into a section on the new tab. Make the section one column wide so the control gets the full width.
5. In the column's properties, tick **Hide label**.

### 4. Add the control to the column

![Add the CIJ Insights Control component](images/install-2-add-component.png)

6. With the column selected, open **Components** in the properties pane and click **+ Component**.
7. The first time, **CIJ Insights Control** may not be listed. Click **Get more components**, find **CIJ Insights Control** and add it.
8. Select **CIJ Insights Control**.

### 5. Choose the settings

![Set the control's options and click Done](images/install-3-settings.png)

| Setting | What it does |
|---|---|
| **Placeholder field** | The column you added in step 2 (filled in for you) |
| **Default date range** | Range selected when the tab opens: last 7, 30 or 90 days, 12 or 24 months. Default: 90 days |
| **Remember the range each user last picked** | **Yes**: reopen on the range the user last picked (per browser). **No**: always start on the default |
| **Heading** | Text at the top of the overview. Leave it empty for *Overview* in each user's language |
| **Show component on** | Web, Mobile and Tablet. Leave all ticked |

9. Click **Done**, then **Save and publish** the form.

Repeat steps 2–5 for the other table (contact or lead) if you want it on both.

## Update

Download the newer managed zip and import it over the installed one. Choose **Upgrade** when asked. Your forms and settings are kept.

## Remove

Remove the control (or its column) from your forms and publish them, then delete the **CIJ Insights Control** solution.

## Good to know

- **Undocumented services**: the control reads data through the Customer Insights - Journeys services that Microsoft's own insights pages use. They aren't documented public APIs, so a Microsoft update could change them; new versions of this control will follow.
- **Permissions**: everything runs as the signed-in user with their own permissions. Nothing is sent outside your Dynamics 365 environment.
- **Load times**: the first visit to a detail page asks the services for a lot of figures and can take several seconds. Returning to it within 5 minutes is instant.
