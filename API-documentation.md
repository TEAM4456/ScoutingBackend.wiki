## Base URL: scouting.frc4456.com/api/v1

## /tba/eventteams?eventid=|event key|

returns the list of competitors in the event as an array

## /tba/teamdistricts?teamid=|team id| or ?teamtag=frc|team id|

returns the list of districts the team has ever been a part of

## /tba/teameventkeys?teamid=`<`team id`>` or ?teamtag=frc`<`team id`>`

returns a list of the event keys of the events the team has ever competed in

## /tba/teaminfo?teamid=`<`team id`>` or ?teamtag=frc`<`team id`>`

returns basic team info

## /tba/teamrobots?teamid=`<`team id`>` or ?teamtag=frc`<`team id`>`

returns a list of robot teams

# NON-TBA ENDPOINTS

## /allopponents?teamid=`<`team id`>` or ?teamtag=frc`<`team id`>`

returns a list of opponents for each event the team has been a part of