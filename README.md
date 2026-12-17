# CIJ Insights Control

A Dynamics 365 Customer Insights - Journeys control for **contact** and **lead** forms. It shows a person's marketing engagement in one place, built on the same insights services as Microsoft's own Insights tab:

- **Overview**: engagement over time, a tile per channel (email, forms, text messages, push, website, events, subscriptions, custom channels, voice and text conversations), segment membership, a breakdown by message, journey, form, link, event and page, and a searchable activity list with CSV export.
- **Detail pages**: click any number on a tile for the same detail page as the built-in insights (figures, charts and tables), plus email and text message previews.
- **Leads with a parent contact**: show the lead, its parent contact, or both combined.
- **Events**: registrations, waitlists, cancellations and check-ins, read from the event records.
- **Languages**: follows each user's Dynamics language and date/number formats (English included; others can be added).

## Download

Get the latest **managed solution** from [Releases](../../releases/latest): `CIJInsightsControl_<version>_managed.zip`.

## Requirements

- Dynamics 365 Customer Insights - Journeys (real-time journeys), in the same environment.
- Users need the security roles they already use to see marketing insights (read access to journeys, emails, forms, segments and event management records).

## Install

1. In [Power Apps](https://make.powerapps.com), pick the environment and go to **Solutions** → **Import solution**.
2. Browse to the downloaded zip and import it.
3. Open the **contact** or **lead** form you want it on (in a solution of your own, not this one).
4. Add a **single line of text** column to a section, ideally in its own tab, for example *Insights*. The control only uses the column as a placeholder: it never reads or changes its value. A new column made for this, such as *Insights placeholder*, is best.
5. Select the column → **Components** → **+ Component** → **CIJ Insights Control**, and set the options:

   | Option | What it does |
   |---|---|
   | Default date range | Range selected when the control opens (7 days to 24 months; default 90 days) |
   | Remember the range each user last picked | Reopen on the user's last choice (per browser) |
   | Heading | Text at the top. Leave empty for *Overview* in the user's language |

6. Hide the column's label, save and publish the form.

## Update

Import the newer managed zip over the existing one. Choose **Upgrade** when asked. Form settings are kept.

## Remove

Remove the control from your forms first, then delete the **CIJ Insights Control** solution.

## Notes

- The control calls Customer Insights - Journeys services that Microsoft's own insights pages use. They aren't public APIs, so a Microsoft update could change them; new versions of this control will follow.
- Figures are read when the tab opens and reused for up to 5 minutes in that browser tab; **Refresh** fetches them again.
- Nothing is sent anywhere outside your Dynamics 365 environment.
