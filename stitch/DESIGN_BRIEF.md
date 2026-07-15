# SETFARM_STITCH_V3_GENERATION_CONTRACT

contract_schema: setfarm.design-generation-targets.v1
product_spec_hash: 5944f1ce9eb5567373a989e3ce9ac4b3e92931a5a1e5f229df03f03e24072134
stage_id: all-targets-preview
Generate exactly 1 screens and no others in this response.
Target device type: DESKTOP.
All visible user-facing text must be in en.

## EXACT_SCREEN_TARGETS
SCREEN_TARGET_1:
- target_ref: TARGET_QUEUE_CONSOLE
- surface_ref: SURF_QUEUE_CONSOLE
- exact_screen_title: Queue Console - Queue Console
- surface_kind: page
- exact_actions:
  - action_ref: ACT_TRIAGE_SELECTED_TICKET
    visible_intent: Triage Selected Ticket
    exact_action_attribute: data-action="ACT_TRIAGE_SELECTED_TICKET"
    exact_input_mappings: ACT_TRIAGE_SELECTED_TICKET.TicketId
    exact_observable_selectors: [{"observableRef":"OBS_TRIAGE_SELECTED_TICKET_STAY_ON_QUEUE_ROUTE","selector":{"kind":"surface","surfaceRef":"SURF_QUEUE_CONSOLE"}},{"observableRef":"OBS_TRIAGE_SELECTED_TICKET_TRIAGE_BUTTON_VISIBILITY","selector":{"actionRef":"ACT_TRIAGE_SELECTED_TICKET","kind":"control"}},{"observableRef":"OBS_TRIAGE_SELECTED_TICKET_TRIAGE_CONFIRMATION_TEXT","selector":{"actionRef":"ACT_TRIAGE_SELECTED_TICKET","kind":"accessibility","name":"Queue triaged","role":"status","surfaceRef":"SURF_QUEUE_CONSOLE"}},{"observableRef":"OBS_TRIAGE_SELECTED_TICKET_TRIAGE_STATUS_VALUE","selector":{"actionRef":"ACT_TRIAGE_SELECTED_TICKET","kind":"accessibility","name":"Triage status","role":"status","surfaceRef":"SURF_QUEUE_CONSOLE"}}]

## MACHINE_READABLE_COMPLETENESS_RULES
- The returned screen title must equal exact_screen_title byte-for-byte. Do not abbreviate, translate, normalize, decorate, or rename it.
- Return exactly one screen for each SCREEN_TARGET and no style-guide, assistant, summary, moodboard, PRD, or extra canvas.
- For every exact_actions entry, render exactly one actionable HTML element and preserve the exact data-action="ACT_*" attribute on that same button, link, or input element.
- Do not put ACT_* only in prose, labels, nearby wrappers, comments, scripts, or a different DOM element; the actionable element itself owns data-action.
- For every exact_input_mappings entry, exactly one value-providing element must preserve data-action-input="ACT_*.field". A checkbox/action element may carry both data-action and data-action-input when it supplies its own value.
- For every exact_observable_selectors entry, preserve the exact selector contract: control selectors bind the same data-action element, surface selectors require one wrapper with data-surface-id equal to the exact SURF_* ref, and accessibility selectors require the exact role plus an explicit aria-label equal to the declared name byte-for-byte on one element. The Setfarm converter assigns semantic observable IDs only after this exact match.
- Do not emit any button, link, input, textarea, select, checkbox, tab, menu item, or other actionable control that is not declared by exact_actions or exact_input_mappings.
- Disabled-looking, placeholder, icon-only, overflow, breadcrumb, navigation, and decorative controls are still controls and are forbidden unless declared above.
- Custom data-action and data-action-input attributes are contractual source, not visual copy. Preserve their exact case and spelling in exported HTML.

## PRODUCT_SCOPE
Product: Queue Console
Goals: On /queue, the Triage action merges the selected ticket into domain state with status 'Ready'. | Triage result survives page reloads via local storage. | After triage the console shows the text 'Queue triaged'. | After triage the console displays the value 'Ready' for the triaged ticket. | After triage the Triage button remains visible and enabled on /queue. | Triage action does not navigate away from /queue.
Do not invent product behavior outside the typed targets above.