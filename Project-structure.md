Design pattern used is Model, View, Controller

models
* card.py
* pawn.py
* game_info.py
* player.py
* network.py

views:
* client_view.py

controllers:
* client.py
* server.py

Controller helper functions
* board_value.py
* card_play_logic
* is_card_play_legal.py
* keezen_bot.py

Thrash:
* board_state_format.py

Files in progress
* board_state_niche_tester.py --> unit test for keezen_bot.py
* board_state_play_legality_unit_test.py --> data for unit test for is_card_play_legal.py
* is_card_play_legal_unit_test.py --> unit test for is_card_play_legal.py