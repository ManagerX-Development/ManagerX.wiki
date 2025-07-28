# Inhaltsverzeichnis
1. [Was ist ManagerX?](#was-ist-managerx)
2. [Alle unsere Commands](#commands)
- 2.1 [Fun](#fun)
- 2.2 [Information](#information)
- 2.3 [Levelsystem](#levelsystem)
- 2.4 [Moderation](#moderation)
- 2.5 [Servermanagent](#servermanagent)
- 2.6 [TempVC](#tempvc)
# Was ist ManagerX?
ManagerX ist ein vielseitiger Discord-Bot, der sowohl Spaß- als auch Moderationsfunktionen bietet. 

Er unterstützt dich dabei, deinen Server zu verwalten, zu organisieren und mit coolen Features die Community zu unterhalten – alles in einem praktischen Paket.

# Commands

### Fun
| Command   | Bescheibung   | 
|------------|------------|
| /connect4 [user]  | Starte ein 4 Gewinnt Spiel mit jemandem!   | 
| /joke | Bekomme ein random joke. |
| /tictactoe [user] | Starte ein Tic Tac Toe Spiel mit jemandem! |
| /weather [city] | Bekomme das Wetter für diese Stadt. |
| /wikipedia [suchbegriff] [sprache] | 🔍 Durchsuche Wikipedia nach Artikeln und Informationen. |
| /wikisearch [suchbegriff] [anzahl] [sprache] | 🔍 Erweiterte Wikipedia-Suche mit mehreren Ergebnissen. |
| /wikirand [sprache] | 🎲 Zeige einen zufälligen Wikipedia-Artikel. |
| /wikistats | 📊 Zeige Bot-Statistiken und Wikipedia-Informationen. |
| /wikicategory [kategorie] [sprache] | 📂 Durchsuche Wikipedia-Kategorien. |
| /wikicache [aktion] | 🗑️ Cache-Management (nur für Administratoren). |

### Information
| Command   | Bescheibung   | 
|------------|------------|
| /serverinfos | Zeigt Discord-Server Informationen an. |
| /userinfo [user] | Zeigt Informationen über den Benutzer an. |

### Levelsystem
| Command   | Bescheibung   | 
|------------|------------|
| /lleaderboard | Zeigt das Server-Leaderboard. |
| /profil [user] | Zeigt dein Profil oder das eines anderen Users. |

### Moderation
| Command   | Bescheibung   | 
|------------|------------|
| /antispam setup [log_channel] [max_messages] [time_frame] | Richte das Anti-Spam-System ein. |
| /antispam set [max_messages] [time_frame] | Ändere Anti-Spam-Parameter. |
| /antispam log-channel [log_channel] | Ändere den Log Channel. |
| /antispam view | Zeige aktuelle Anti-Spam-Einstellungen an. |
| /antispam logs [limit] | Zeige Anti-Spam-Logs an. |
| /antispam clear | Lösche alle Anti-Spam-Logs für diesen Server. |
| /antispam whitelist [user] | Füge einen Benutzer zur Whitelist hinzu. |
| /antispam disable | Deaktiviere das Anti-Spam-System. |
| /ban [member] [reason] [delete_messages] | Bannt ein Mitglied vom Server. |
| /kick [member] [reason] | Kickt ein Mitglied vom Server. |
| /timeout [member] [duration] | Verstzt ein Mitglied in Timeout. |
| /untimeout [member] [reason] | Hebt Timeout auf. |
| /votekick [member] [reason] | Mache ein Votekick. |
| /slowmode [time] [reason] | Setze ein Slowmode. |
| /notes add [user] [content] | Speichere eine Notiz für einen User. |
| /notes list [user] | Zeige alle Notizen eines Users an. |
| /notes delete [user] [note_id] | Lösche eine Notiz eines User. |
| /warn [user] [reason ] | Verwarne einen Nutzer. |
| /warnings [user] | Zeige alle Warns an. |
| /unwarn [user] [warn_id] | Unwarn einen Nutzer. |

### Serververwaltung
| Command   | Bescheibung   | 
|------------|------------|
| /autodelete setup [channel] [duration] [exelude_pinned] [exclude_bots] | Richte AutoDelete für einen Kanal ein. |
| /autodelete list | Zeigt alle aktiven AutoDelete-Kanäl. |
| /autodelete remove [channel] | löscht einen Kanal vom Autodelete. |
| /autodelete stats [channel] | Zeigt Stats an von einen Kanal. |
| /autodelete test [channel] | Testet die AutoDelete Funktion für einen Kanal. |
| /globchat_setup [channel] | Richte den Globalchat ein. |
| /globalchat_remove | deaktivere den Globalchat |
| /globalchat_stats | Globalchat Stats. |
| /globalchat_settings [filter_enabled] [nsfw_filter] [embed_color] [max-message_length] | Globalchat Einstellung. |
| /setlogchannel [channel] [log_type] | Richtige das Loggingmodul ein. |
| /removelogchannel [log_type] | lösch das Loggingtype. |
| /logstatus | Zeigt die Log-Einstellung. |
| /stats | Server Aktivitäts Stats. |
| /globlalstats | Globale Level & Erfolge. |
| /leaderboard [type] | Rangliste. |
| /achievements | Erfolge. |
| /stats_info | bekomme infos. |

### tempvc
| Command   | Bescheibung   | 
|------------|------------|
| /create [creator_channel] [category] | Erstelle ein VC-Erstellungsystem. |
| /remove | Lösche das System. |
| /settings | Zeige die aktuellen TempVC Einstellung. |