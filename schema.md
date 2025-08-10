## NBA Datasets Schema

Generated: 2025-08-10T16:52:22Z

### Summary

| Dataset | Rows | Size (bytes) | Modified (UTC) |
|---|---:|---:|---|
| advanced | 32606 | 4525235 | 2025-08-10T19:54:05Z |
| allstarselections | 2004 | 87799 | 2025-08-10T19:54:05Z |
| draftpickhistory | 8324 | 450689 | 2025-08-10T19:54:05Z |
| endofseasonteams | 2187 | 107008 | 2025-08-10T19:54:05Z |
| endofseasonteamsvoting | 4413 | 319129 | 2025-08-10T19:54:05Z |
| games | 71879 | 9541007 | 2025-08-10T19:53:37Z |
| leagueschedule2425 | 1408 | 147173 | 2025-08-10T19:53:37Z |
| opponentstatsper100poss | 1432 | 210938 | 2025-08-10T19:54:05Z |
| opponentstatspergame | 1876 | 264413 | 2025-08-10T19:54:05Z |
| opponenttotals | 1876 | 267774 | 2025-08-10T19:54:05Z |
| per100poss | 26959 | 4114524 | 2025-08-10T19:54:05Z |
| per36minutes | 31523 | 4481308 | 2025-08-10T19:54:05Z |
| playerawardshares | 3398 | 206145 | 2025-08-10T19:54:05Z |
| playercareerinfo | 5313 | 499513 | 2025-08-10T19:54:05Z |
| playerpergame | 32606 | 4581809 | 2025-08-10T19:54:05Z |
| playerplaybyplay | 17521 | 1705290 | 2025-08-10T19:54:05Z |
| players | 6533 | 489027 | 2025-08-10T19:53:35Z |
| playerseasoninfo | 32606 | 1447017 | 2025-08-10T19:54:05Z |
| playershooting | 17521 | 2750320 | 2025-08-10T19:54:05Z |
| playerstatistics | 1627438 | 306993983 | 2025-08-10T19:53:37Z |
| playertotals | 32606 | 4392330 | 2025-08-10T19:54:05Z |
| teamabbrev | 1788 | 63614 | 2025-08-10T19:54:05Z |
| teamhistories | 140 | 6947 | 2025-08-10T19:53:37Z |
| teamstatistics | 143758 | 28290569 | 2025-08-10T19:53:37Z |
| teamstatsper100poss | 1432 | 210834 | 2025-08-10T19:54:05Z |
| teamstatspergame | 1876 | 270578 | 2025-08-10T19:54:05Z |
| teamsummaries | 1876 | 328528 | 2025-08-10T19:54:05Z |
| teamtotals | 1876 | 273929 | 2025-08-10T19:54:05Z |

### Details

#### advanced
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\advanced.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, player, player_id, age, team, pos, g, gs, mp, per, ts_percent, x3p_ar, f_tr, orb_percent, drb_percent, trb_percent, ast_percent, stl_percent, blk_percent, tov_percent, usg_percent, ows, dws, ws, ws_48, obpm, dbpm, bpm, vorp
- **rows**: 32606
- **size_bytes**: 4525235
- **modified_utc**: 2025-08-10T19:54:05Z

#### allstarselections
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\allstarselections.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: player, player_id, team, season, lg, replaced
- **rows**: 2004
- **size_bytes**: 87799
- **modified_utc**: 2025-08-10T19:54:05Z

#### draftpickhistory
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\draftpickhistory.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, overall_pick, round, tm, player, player_id, college
- **rows**: 8324
- **size_bytes**: 450689
- **modified_utc**: 2025-08-10T19:54:05Z

#### endofseasonteams
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\endofseasonteams.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, type, number_tm, player, player_id, position
- **rows**: 2187
- **size_bytes**: 107008
- **modified_utc**: 2025-08-10T19:54:05Z

#### endofseasonteamsvoting
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\endofseasonteamsvoting.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, type, number_tm, position, player, player_id, age, pts_won, pts_max, share, x1st_tm, x2nd_tm, x3rd_tm
- **rows**: 4413
- **size_bytes**: 319129
- **modified_utc**: 2025-08-10T19:54:05Z

#### games
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\games.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: gameId, gameDate, hometeamCity, hometeamName, hometeamId, awayteamCity, awayteamName, awayteamId, homeScore, awayScore, winner, gameType, attendance, arenaId, gameLabel, gameSubLabel, seriesGameNumber
- **rows**: 71879
- **size_bytes**: 9541007
- **modified_utc**: 2025-08-10T19:53:37Z

#### leagueschedule2425
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\leagueschedule2425.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: gameId, gameDateTimeEst, gameDay, arenaCity, arenaState, arenaName, gameLabel, gameSubLabel, gameSubtype, gameSequence, seriesGameNumber, seriesText, weekNumber, hometeamId, awayteamId
- **rows**: 1408
- **size_bytes**: 147173
- **modified_utc**: 2025-08-10T19:53:37Z

#### opponentstatsper100poss
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\opponentstatsper100poss.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, team, abbreviation, playoffs, g, mp, opp_fg_per_100_poss, opp_fga_per_100_poss, opp_fg_percent, opp_x3p_per_100_poss, opp_x3pa_per_100_poss, opp_x3p_percent, opp_x2p_per_100_poss, opp_x2pa_per_100_poss, opp_x2p_percent, opp_ft_per_100_poss, opp_fta_per_100_poss, opp_ft_percent, opp_orb_per_100_poss, opp_drb_per_100_poss, opp_trb_per_100_poss, opp_ast_per_100_poss, opp_stl_per_100_poss, opp_blk_per_100_poss, opp_tov_per_100_poss, opp_pf_per_100_poss, opp_pts_per_100_poss
- **rows**: 1432
- **size_bytes**: 210938
- **modified_utc**: 2025-08-10T19:54:05Z

#### opponentstatspergame
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\opponentstatspergame.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, team, abbreviation, playoffs, g, mp_per_game, opp_fg_per_game, opp_fga_per_game, opp_fg_percent, opp_x3p_per_game, opp_x3pa_per_game, opp_x3p_percent, opp_x2p_per_game, opp_x2pa_per_game, opp_x2p_percent, opp_ft_per_game, opp_fta_per_game, opp_ft_percent, opp_orb_per_game, opp_drb_per_game, opp_trb_per_game, opp_ast_per_game, opp_stl_per_game, opp_blk_per_game, opp_tov_per_game, opp_pf_per_game, opp_pts_per_game
- **rows**: 1876
- **size_bytes**: 264413
- **modified_utc**: 2025-08-10T19:54:05Z

#### opponenttotals
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\opponenttotals.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, team, abbreviation, playoffs, g, mp, opp_fg, opp_fga, opp_fg_percent, opp_x3p, opp_x3pa, opp_x3p_percent, opp_x2p, opp_x2pa, opp_x2p_percent, opp_ft, opp_fta, opp_ft_percent, opp_orb, opp_drb, opp_trb, opp_ast, opp_stl, opp_blk, opp_tov, opp_pf, opp_pts
- **rows**: 1876
- **size_bytes**: 267774
- **modified_utc**: 2025-08-10T19:54:05Z

#### per100poss
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\per100poss.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, player, player_id, age, team, pos, g, gs, mp, fg_per_100_poss, fga_per_100_poss, fg_percent, x3p_per_100_poss, x3pa_per_100_poss, x3p_percent, x2p_per_100_poss, x2pa_per_100_poss, x2p_percent, e_fg_percent, ft_per_100_poss, fta_per_100_poss, ft_percent, orb_per_100_poss, drb_per_100_poss, trb_per_100_poss, ast_per_100_poss, stl_per_100_poss, blk_per_100_poss, tov_per_100_poss, pf_per_100_poss, pts_per_100_poss, o_rtg, d_rtg
- **rows**: 26959
- **size_bytes**: 4114524
- **modified_utc**: 2025-08-10T19:54:05Z

#### per36minutes
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\per36minutes.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, player, player_id, age, team, pos, g, gs, mp, fg_per_36_min, fga_per_36_min, fg_percent, x3p_per_36_min, x3pa_per_36_min, x3p_percent, x2p_per_36_min, x2pa_per_36_min, x2p_percent, e_fg_percent, ft_per_36_min, fta_per_36_min, ft_percent, orb_per_36_min, drb_per_36_min, trb_per_36_min, ast_per_36_min, stl_per_36_min, blk_per_36_min, tov_per_36_min, pf_per_36_min, pts_per_36_min
- **rows**: 31523
- **size_bytes**: 4481308
- **modified_utc**: 2025-08-10T19:54:05Z

#### playerawardshares
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\playerawardshares.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, award, player, player_id, age, first, pts_won, pts_max, share, winner
- **rows**: 3398
- **size_bytes**: 206145
- **modified_utc**: 2025-08-10T19:54:05Z

#### playercareerinfo
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\playercareerinfo.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: player, player_id, pos, ht_in_in, wt, birth_date, colleges, from, to, debut, hof
- **rows**: 5313
- **size_bytes**: 499513
- **modified_utc**: 2025-08-10T19:54:05Z

#### playerpergame
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\playerpergame.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, player, player_id, age, team, pos, g, gs, mp_per_game, fg_per_game, fga_per_game, fg_percent, x3p_per_game, x3pa_per_game, x3p_percent, x2p_per_game, x2pa_per_game, x2p_percent, e_fg_percent, ft_per_game, fta_per_game, ft_percent, orb_per_game, drb_per_game, trb_per_game, ast_per_game, stl_per_game, blk_per_game, tov_per_game, pf_per_game, pts_per_game
- **rows**: 32606
- **size_bytes**: 4581809
- **modified_utc**: 2025-08-10T19:54:05Z

#### playerplaybyplay
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\playerplaybyplay.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, player, player_id, age, team, pos, g, gs, mp, pg_percent, sg_percent, sf_percent, pf_percent, c_percent, on_court_plus_minus_per_100_poss, net_plus_minus_per_100_poss, bad_pass_turnover, lost_ball_turnover, shooting_foul_committed, offensive_foul_committed, shooting_foul_drawn, offensive_foul_drawn, points_generated_by_assists, and1, fga_blocked
- **rows**: 17521
- **size_bytes**: 1705290
- **modified_utc**: 2025-08-10T19:54:05Z

#### players
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\players.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: personId, firstName, lastName, birthdate, lastAttended, country, height, bodyWeight, guard, forward, center, draftYear, draftRound, draftNumber
- **rows**: 6533
- **size_bytes**: 489027
- **modified_utc**: 2025-08-10T19:53:35Z

#### playerseasoninfo
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\playerseasoninfo.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, player, player_id, age, team, pos, experience
- **rows**: 32606
- **size_bytes**: 1447017
- **modified_utc**: 2025-08-10T19:54:05Z

#### playershooting
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\playershooting.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, player, player_id, age, team, pos, g, gs, mp, fg_percent, avg_dist_fga, percent_fga_from_x2p_range, percent_fga_from_x0_3_range, percent_fga_from_x3_10_range, percent_fga_from_x10_16_range, percent_fga_from_x16_3p_range, percent_fga_from_x3p_range, fg_percent_from_x2p_range, fg_percent_from_x0_3_range, fg_percent_from_x3_10_range, fg_percent_from_x10_16_range, fg_percent_from_x16_3p_range, fg_percent_from_x3p_range, percent_assisted_x2p_fg, percent_assisted_x3p_fg, percent_dunks_of_fga, num_of_dunks, percent_corner_3s_of_3pa, corner_3_point_percent, num_heaves_attempted, num_heaves_made
- **rows**: 17521
- **size_bytes**: 2750320
- **modified_utc**: 2025-08-10T19:54:05Z

#### playerstatistics
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\playerstatistics.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: firstName, lastName, personId, gameId, gameDate, playerteamCity, playerteamName, opponentteamCity, opponentteamName, gameType, gameLabel, gameSubLabel, seriesGameNumber, win, home, numMinutes, points, assists, blocks, steals, fieldGoalsAttempted, fieldGoalsMade, fieldGoalsPercentage, threePointersAttempted, threePointersMade, threePointersPercentage, freeThrowsAttempted, freeThrowsMade, freeThrowsPercentage, reboundsDefensive, reboundsOffensive, reboundsTotal, foulsPersonal, turnovers, plusMinusPoints
- **rows**: 1627438
- **size_bytes**: 306993983
- **modified_utc**: 2025-08-10T19:53:37Z

#### playertotals
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\playertotals.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, player, player_id, age, team, pos, g, gs, mp, fg, fga, fg_percent, x3p, x3pa, x3p_percent, x2p, x2pa, x2p_percent, e_fg_percent, ft, fta, ft_percent, orb, drb, trb, ast, stl, blk, tov, pf, pts, trp_dbl
- **rows**: 32606
- **size_bytes**: 4392330
- **modified_utc**: 2025-08-10T19:54:05Z

#### teamabbrev
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\teamabbrev.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, team, abbreviation, playoffs
- **rows**: 1788
- **size_bytes**: 63614
- **modified_utc**: 2025-08-10T19:54:05Z

#### teamhistories
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\teamhistories.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: teamId, teamCity, teamName, teamAbbrev, seasonFounded, seasonActiveTill, league
- **rows**: 140
- **size_bytes**: 6947
- **modified_utc**: 2025-08-10T19:53:37Z

#### teamstatistics
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\teamstatistics.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: gameId, gameDate, teamCity, teamName, teamId, opponentTeamCity, opponentTeamName, opponentTeamId, home, win, teamScore, opponentScore, assists, blocks, steals, fieldGoalsAttempted, fieldGoalsMade, fieldGoalsPercentage, threePointersAttempted, threePointersMade, threePointersPercentage, freeThrowsAttempted, freeThrowsMade, freeThrowsPercentage, reboundsDefensive, reboundsOffensive, reboundsTotal, foulsPersonal, turnovers, plusMinusPoints, numMinutes, q1Points, q2Points, q3Points, q4Points, benchPoints, biggestLead, biggestScoringRun, leadChanges, pointsFastBreak, pointsFromTurnovers, pointsInThePaint, pointsSecondChance, timesTied, timeoutsRemaining, seasonWins, seasonLosses, coachId
- **rows**: 143758
- **size_bytes**: 28290569
- **modified_utc**: 2025-08-10T19:53:37Z

#### teamstatsper100poss
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\teamstatsper100poss.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, team, abbreviation, playoffs, g, mp, fg_per_100_poss, fga_per_100_poss, fg_percent, x3p_per_100_poss, x3pa_per_100_poss, x3p_percent, x2p_per_100_poss, x2pa_per_100_poss, x2p_percent, ft_per_100_poss, fta_per_100_poss, ft_percent, orb_per_100_poss, drb_per_100_poss, trb_per_100_poss, ast_per_100_poss, stl_per_100_poss, blk_per_100_poss, tov_per_100_poss, pf_per_100_poss, pts_per_100_poss
- **rows**: 1432
- **size_bytes**: 210834
- **modified_utc**: 2025-08-10T19:54:05Z

#### teamstatspergame
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\teamstatspergame.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, team, abbreviation, playoffs, g, mp_per_game, fg_per_game, fga_per_game, fg_percent, x3p_per_game, x3pa_per_game, x3p_percent, x2p_per_game, x2pa_per_game, x2p_percent, ft_per_game, fta_per_game, ft_percent, orb_per_game, drb_per_game, trb_per_game, ast_per_game, stl_per_game, blk_per_game, tov_per_game, pf_per_game, pts_per_game
- **rows**: 1876
- **size_bytes**: 270578
- **modified_utc**: 2025-08-10T19:54:05Z

#### teamsummaries
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\teamsummaries.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, team, abbreviation, playoffs, age, w, l, pw, pl, mov, sos, srs, o_rtg, d_rtg, n_rtg, pace, f_tr, x3p_ar, ts_percent, e_fg_percent, tov_percent, orb_percent, ft_fga, opp_e_fg_percent, opp_tov_percent, drb_percent, opp_ft_fga, arena, attend, attend_g
- **rows**: 1876
- **size_bytes**: 328528
- **modified_utc**: 2025-08-10T19:54:05Z

#### teamtotals
- **file**: C:\Users\nickt\Documents\github_desktop\nba_dex\csv\teamtotals.csv
- **format**: csv (, delimited)
- **encoding**: utf-8
- **header**: yes
- **columns**: season, lg, team, abbreviation, playoffs, g, mp, fg, fga, fg_percent, x3p, x3pa, x3p_percent, x2p, x2pa, x2p_percent, ft, fta, ft_percent, orb, drb, trb, ast, stl, blk, tov, pf, pts
- **rows**: 1876
- **size_bytes**: 273929
- **modified_utc**: 2025-08-10T19:54:05Z


