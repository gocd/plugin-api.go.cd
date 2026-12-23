# Requests from the GoCD server

Implement Notifications Interested In and a handler for each notification your plugin requests.

* [Notifications Interested In](#notifications-interested-in)
* [Stage Status Changed](#stage-status-changed)
* [Agent Status Changed](#agent-status-changed)
* [Job Status Changed](#job-status-changed) (proposed in 5.0)

These are general purpose messages that a plugin may implement to allow users to configure the plugin through the browser.

* [Get Settings View](#get-settings-view)
* [Get Plugin Configuration](#get-plugin-configuration)
* [Validate Plugin Configuration](#validate-plugin-configuration)
