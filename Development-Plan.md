This page summarized the desired long-term development plan for the PQ9 EGSE.

* Limiting the length of the history and console tabs to a fixed maximum of entries to avoid memory overrun
* Re-think how to display the different tabs: history and SW update would need to be linked to the current GUI. The history tab might be displayed in the downlink section by adding a tab while probably the SW update should be moved to a separate page (which might be in the future only displayed for users having high-enough rights). It would also be helpful to split the tabs in the downlink and uplink sections by SpaceSystem: this would allow us to limit the complexity and make operations a bit more intuitive.
* SW update webpage taking a firmware file and generating upload commands in real-time. This page should support live operations, including resuming an upload session.
* Add history tab to the GUI
* SSL Certificate (to be added optionally) to protect sessions. The certificate should protect the HTML pages and the websocket. Not sure how to handle the certificate exchange with the clients. It might be a way to authenticate the clients (the ones having a valid public key) from unwanted users.
