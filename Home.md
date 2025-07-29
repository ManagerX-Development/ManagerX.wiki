# 📘 Inhaltsverzeichnis
1. [Was ist ManagerX?](#was-ist-managerx)
2. [Funktionen](#funktionen)
3. [Alle unsere Commands](#alle-unsere-commands)
   - [🎮 Fun](#fun)
   - [ℹ️ Information](#information)
   - [📈 Levelsystem](#levelsystem)
   - [🛠️ Moderation](#moderation)
   - [⚙️ Serververwaltung](#serververwaltung)
   - [🎧 TempVC](#tempvc)

---

# Was ist ManagerX?

**ManagerX** ist ein vielseitiger Discord-Bot, der sowohl Spaß- als auch Moderationsfunktionen bietet.  
Er unterstützt dich dabei, deinen Server zu verwalten, zu organisieren und mit coolen Features die Community zu unterhalten – alles in einem praktischen Paket.

---

# Funktionen

Unser Bot bietet viele Funktionen in folgenden Bereichen:

- 🛠️ Moderation  
- 🎮 Fun  
- ⚙️ Serververwaltung  
- 🎧 TempVC-System  
- 📈 Levelsystem  

---

# Alle unsere Commands

---

## 🎮 Fun

| Command | Beschreibung |
|--------|--------------|
| `/connect4 [user]` | Starte ein 4-Gewinnt-Spiel mit jemandem! |
| `/joke` | Erhalte einen zufälligen Witz. |
| `/tictactoe [user]` | Starte ein Tic-Tac-Toe-Spiel mit jemandem! |
| `/weather [city]` | Zeigt das aktuelle Wetter für die angegebene Stadt. |
| `/wikipedia [suchbegriff] [sprache]` | 🔍 Durchsuche Wikipedia nach Artikeln und Infos. |
| `/wikisearch [suchbegriff] [anzahl] [sprache]` | 🔍 Erweiterte Wikipedia-Suche mit mehreren Ergebnissen. |
| `/wikirand [sprache]` | 🎲 Zufälliger Wikipedia-Artikel. |
| `/wikistats` | 📊 Bot- und Wikipedia-Statistiken anzeigen. |
| `/wikicategory [kategorie] [sprache]` | 📂 Durchsuche eine Wikipedia-Kategorie. |
| `/wikicache [aktion]` | 🗑️ Cache-Management (nur für Admins). |

---

## ℹ️ Information

| Command | Beschreibung |
|--------|--------------|
| `/serverinfos` | Zeigt Informationen über den Discord-Server. |
| `/userinfo [user]` | Zeigt Informationen über einen Benutzer. |

---

## 📈 Levelsystem

| Command | Beschreibung |
|--------|--------------|
| `/levelsystem leaderboard` | Zeigt das Server-Leaderboard. |
| `/levelsystem profil [user]` | Zeigt dein Profil oder das eines anderen Users. |
| `/levelsystem enable`| Aktiviert das Levelsystem. |
| `/levelsystem disable` | Deaktiviert das Levelsystem. |
| `/levelsystem status` | Zeige den Status des Levelsystem. |
| `/levelrole add [level] [role]` | Fügt eine Level Rolle hinzu. |
| `/levelrole edit [level] [neu_rolle]` | Bearbeitet eine bestehende Level-Rolle. |
| `/levelrole remove [level]` | Entfernt eine Level-Rolle. |
| `/levelrole list` | Zeigt alle konfigurierten Level-Rollen. |
---

## 🛠️ Moderation

| Command | Beschreibung |
|--------|--------------|
| `/antispam setup [log_channel] [max_messages] [time_frame]` | Richte das Anti-Spam-System ein. |
| `/antispam set [max_messages] [time_frame]` | Ändere Anti-Spam-Parameter. |
| `/antispam log-channel [log_channel]` | Ändere den Log-Channel. |
| `/antispam view` | Zeige aktuelle Anti-Spam-Einstellungen an. |
| `/antispam logs [limit]` | Zeige Anti-Spam-Logs an. |
| `/antispam clear` | Lösche alle Anti-Spam-Logs. |
| `/antispam whitelist [user]` | Füge einen Benutzer zur Whitelist hinzu. |
| `/antispam disable` | Deaktiviere das Anti-Spam-System. |
| `/ban [member] [reason] [delete_messages]` | Bannt ein Mitglied vom Server. |
| `/kick [member] [reason]` | Kickt ein Mitglied vom Server. |
| `/timeout [member] [duration]` | Setzt ein Mitglied in den Timeout. |
| `/untimeout [member] [reason]` | Hebt den Timeout auf. |
| `/votekick [member] [reason]` | Starte eine Abstimmung zum Kicken eines Mitglieds. |
| `/slowmode [time] [reason]` | Setzt den Slowmode im Kanal. |
| `/notes add [user] [content]` | Speichere eine Notiz zu einem User. |
| `/notes list [user]` | Zeige alle Notizen eines Users an. |
| `/notes delete [user] [note_id]` | Lösche eine bestimmte Notiz eines Users. |
| `/warn [user] [reason]` | Verwarne einen Nutzer. |
| `/warnings [user]` | Zeige alle Verwarnungen eines Users. |
| `/unwarn [user] [warn_id]` | Entferne eine Verwarnung. |

---

## ⚙️ Serververwaltung

| Command | Beschreibung |
|--------|--------------|
| `/autodelete setup [channel] [duration] [exclude_pinned] [exclude_bots]` | Aktiviere AutoDelete für einen Kanal. |
| `/autodelete list` | Zeige alle aktiven AutoDelete-Kanäle. |
| `/autodelete remove [channel]` | Entfernt einen Kanal aus AutoDelete. |
| `/autodelete stats [channel]` | Zeigt AutoDelete-Statistiken an. |
| `/autodelete test [channel]` | Testet AutoDelete im Kanal. |
| `/globchat_setup [channel]` | Richtet den Globalchat in einem Kanal ein. |
| `/globalchat_remove` | Deaktiviert den Globalchat. |
| `/globalchat_stats` | Zeigt Statistiken zum Globalchat. |
| `/globalchat_settings [filter_enabled] [nsfw_filter] [embed_color] [max_message_length]` | Bearbeite die Globalchat-Einstellungen. |
| `/setlogchannel [channel] [log_type]` | Legt einen Log-Channel fest. |
| `/removelogchannel [log_type]` | Entfernt einen Loggingtyp. |
| `/logstatus` | Zeigt die aktuellen Log-Einstellungen. |
| `/stats` | Zeigt Serveraktivität an. |
| `/globalstats` | Zeigt globale Level- und Erfolgsstatistiken. |
| `/leaderboard [type]` | Zeigt die globale Rangliste. |
| `/achievements` | Zeigt deine Erfolge. |
| `/stats_info` | Zeigt deine Statistiken. |

---

## 🎧 TempVC

| Command | Beschreibung |
|--------|--------------|
| `/create [creator_channel] [category]` | Erstellt ein System für temporäre Voice-Channels. |
| `/remove` | Entfernt das TempVC-System. |
| `/settings` | Zeigt die aktuellen TempVC-Einstellungen. |


# Einrichtung
Folge diesen Schritten, um den Bot auf deinem Server einzurichten:
1. **Installiere die notwendigen Programme:**  
   - Lade dir [PyCharm](https://www.jetbrains.com/pycharm/download/?section=windows) herunter – eine Entwicklungsumgebung für Python.  
   - Lade dir [Python](https://www.python.org/downloads/) herunter – die Programmiersprache, die der Bot nutzt. 
   - Lade dir [Git](https://git-scm.com/downloads) herunter - für Repositories klonen. 
2.
Dann führe diesen Git Command aus im Terminal
```bash
git clone https://github.com/Oppro-net-Development/ManagerX.git
``` 

Dann laden sie die Librays runter mit diesen command
```bash
pip install -r req.txt
```