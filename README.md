# Menos-ai-bot
from kik import KikClient  class EchoBot(KikClient):     def on_chat_message_received(self, chat_message):         self.send_chat_message(chat_message.from_jid, "وصلت رسالتك!")  bot = EchoBot("your_username", "your_password") bot.run()
