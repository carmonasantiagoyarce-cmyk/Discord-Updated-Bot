¿Como modificar este bot?

primero que todo vamos a botToken.txt y insertamos nuestro token, esto por seguridad, despues de eso nuestro bot correra con normalidad

¿Como hacer nuevos comandos?
Primero que todo copia el siguiente codigo

@bot.command()
async def nombre del comando(ctx):
      lo que haras con el comando (numeros random,IA o un juego :v)
      # para mandar texto al chat se utilisa el comando de abajo
      await ctx.send("lo que vallas a enviar (imagenes,texto,emojis)")

Funciones externas
El codigo Bot.py tiene integrado el import bot_logic que es un modulo con bastantes funciones, tu puedes crear
tus propias funciones y hacerlas funcionales en el codigo del bot (Bot.Py) integrandolas con @bot.command() (codigo de arriba)

Listo, eso seria todo
