1. ## Testing procedure
This is the method through which the plugin should be tested.

#### Prerequisites
Tests should be run on a new copy of SpongeVanilla with a new copy of Ray installed. No other plugins should be installed until reaching the conficts section. No configuration should exist for Ray.

#### Ray functionality tests
Gather two players and begin the following for both players. One should be OP and one should not be. Ensure adequate command permissions for non-op player.

1. 1. Join the server.
1. 2. Send a chat message. As the operator, make sure the message contains the url github.com.
1. 3. View the tablist.
1. 4. Type "/msg [player] hello" as one player.
1. 5. Type "/r hi" as the other player.
1. 6. As the operator, type /ray format.
1. 7. Follow the instructions and create a format for each of the format locations. Each should be an event format triggered by "afk". (Using afk allows commands to control it easily.)
1. 8. Restart the server and rejoin.
1. 9. Type /afk to verify the formats.
1. 10. As the operator, type /ch setup advanced.
1. 11. As the non-operator, type /ch join global.
1. 12. As the operator, type /ch join mod.
1. 13. Type "hello" into chat as both players.
1. 14. As the operator, type /ch join local.
1. 15. Ensure proximity to each other within 250 radial blocks.
1. 16. Type "hello" into chat as both players.
1. 17. As the operator, type /ray channel.
1. 18. Follow the instructions to create any channel.
1. 19. Type /ch and verify that the number of channels is correct.
1. 20. Type /ch help and test every command.
1. 21. Type /ch who for each channel and verify number of players.
1. 22. As the operator, type /ray announce.
1. 23. Follow the instructions and setup an announcement.
1. 24. Note when announcements appear.
1. 25. As the operator, type /ray lock.
1. 26. Type any message into chat.
1. 27. As the operator, type /ray lock and then /ray filter.
1. 28. Type a message with profanities, correctly spelled, into chat.
1. 29. As the operator, type /ray filter.
1. 30. Type the same message into chat.
1. 31. Test commands... TODO this
1. 32. Note any errors or incorrect functionality and compile an error report. Submit as an issue.
#### Advanced Ray tests
This requires 3 players. Ensure adequate command permissions for players.
TODO this
#### Conflicts tests
TODO this

### Error reports
An error report should look like this:


On step X, this stack trace occurred:
[haste or paste for stacktrace found in console]
On step Y, these stack traces occurred:
[haste or paste for each stack trace]

On step Z, incorrect functionality was noted. Expected to see "Wundero: hello from github.com!" with "github.com" being clickable and taking you to https://github.com/, however "Wundero: hello from !" was returned, with no clickable text.