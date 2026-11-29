"""
Режим группы.

Когда бота добавляют в группу, он здоровается и дальше отвечает только на
команды, без клавиатур и кнопок. Заявки, поддержка и дни рождения работают
в личке с ботом.

Если человек не подписан на канал, бот просит подписаться.

Файл лежит рядом с main.py, main.py его подключает.
"""

import html
import logging

from aiogram import F, Router
from aiogram.filters import Command
from aiogram.types import (
    BotCommand,
    BotCommandScopeAllGroupChats,
    ChatMemberUpdated,
    Message,
)

BOT_USERNAME = ""  # main.py заполняет при запуске

COMMANDS = [
    BotCommand(command="help", description="Список команд"),
    BotCommand(command="post", description="Как предложить пост"),
    BotCommand(command="faq", description="Как пользоваться ботом"),
    BotCommand(command="birthday", description="День рождения"),
    BotCommand(command="support", description="Написать админу"),
]


def set_bot_username(username):
    global BOT_USERNAME
    BOT_USERNAME = username or ""


def mention() -> str:
    return f"@{BOT_USERNAME}" if BOT_USERNAME else "бота"


# ==================================================
# ТЕКСТЫ (правь как хочешь)
# ==================================================

def greeting_text(channel_url: str) -> str:
    return (
        "Здравствуйте!\n\n"
        "Скидывайте свои посты, мы опубликуем их в канале.\n\n"
        f"Чтобы отправить пост, напишите боту в личку: {mention()}\n"
        "Нажмите «Предложить пост» и пришлите то, что хотите опубликовать. "
        "Можно и анонимно.\n\n"
        f"Пользоваться ботом могут только подписчики канала: {channel_url}\n\n"
        "Все команды: /help"
    )


def help_text() -> str:
    return (
        "Команды бота:\n\n"
        "/post — как предложить пост\n"
        "/faq — как пользоваться ботом\n"
        "/birthday — день рождения\n"
        "/support — написать админу\n\n"
        f"Посты и обращения принимаются в личке: {mention()}"
    )


def post_text() -> str:
    return (
        "Чтобы предложить пост, напишите боту в личку: "
        f"{mention()}\n\n"
        "Нажмите «Предложить пост», пришлите текст, фото, видео или стикер "
        "и выберите, как подписать: с именем или анонимно. "
        "Админ посмотрит и опубликует в канале."
    )


def faq_text() -> str:
    return (
        f"Как пользоваться ботом. Откройте {mention()} и:\n\n"
        "1. Нажмите «Предложить пост»\n"
        "2. Пришлите текст, фото, видео или стикер\n"
        "3. Выберите, как подписать: с именем или анонимно\n"
        "4. Админ посмотрит заявку, а когда пост выйдет, бот пришлёт ссылку\n\n"
        "Новый пост можно отправлять раз в 5 минут. "
        "Если пост не подошёл, бот напишет причину."
    )


def birthday_text() -> str:
    return (
        "В боте можно указать свою дату рождения, и он поздравит вас в этот день. "
        "А ещё можно поздравить друга: бот отправит поздравление сразу "
        "или в день его рождения.\n\n"
        f"Откройте {mention()} и нажмите «День рождения»."
    )


def support_text() -> str:
    return (
        f"Если есть вопрос, напишите боту в личку: {mention()}, "
        "кнопка «Поддержка». Админ ответит вам там."
    )


def subscribe_text(name: str, channel_url: str) -> str:
    return (
        f"{html.escape(name)}, чтобы пользоваться ботом, подпишитесь на канал: "
        f"{channel_url}\n\n"
        "Как подпишетесь, напишите команду ещё раз."
    )


# ==================================================
# РОУТЕР ДЛЯ ГРУПП
# ==================================================

def create_group_router(bot, is_subscribed, admin_id: int, channel_url: str) -> Router:
    router = Router(name="group")
    # Этот роутер видит только сообщения из групп и супергрупп
    router.message.filter(F.chat.type.in_({"group", "supergroup"}))

    async def allowed(message: Message) -> bool:
        """Пускает админа и подписчиков канала, остальным предлагает подписаться."""
        user = message.from_user
        if user is None:
            return False
        if user.id == admin_id:
            return True
        if await is_subscribed(user.id):
            return True
        await message.reply(subscribe_text(user.first_name or "Привет", channel_url))
        return False

    @router.message(Command("start", "help"))
    async def cmd_help(message: Message):
        if await allowed(message):
            await message.reply(help_text())

    @router.message(Command("post"))
    async def cmd_post(message: Message):
        if await allowed(message):
            await message.reply(post_text())

    @router.message(Command("faq"))
    async def cmd_faq(message: Message):
        if await allowed(message):
            await message.reply(faq_text())

    @router.message(Command("birthday"))
    async def cmd_birthday(message: Message):
        if await allowed(message):
            await message.reply(birthday_text())

    @router.message(Command("support"))
    async def cmd_support(message: Message):
        if await allowed(message):
            await message.reply(support_text())

    @router.my_chat_member()
    async def bot_added(event: ChatMemberUpdated):
        """Бота добавили в группу: здоровается и говорит, что делать."""
        if event.chat.type not in ("group", "supergroup"):
            return
        old = event.old_chat_member.status
        new = event.new_chat_member.status
        if old in ("left", "kicked") and new in ("member", "administrator"):
            try:
                await bot.send_message(event.chat.id, greeting_text(channel_url))
            except Exception as e:
                logging.warning(f"Не удалось поздороваться в группе {event.chat.id}: {e}")

    return router


async def setup_group_commands(bot):
    """Показывает команды в меню «/» в группах."""
    await bot.set_my_commands(COMMANDS, scope=BotCommandScopeAllGroupChats())
