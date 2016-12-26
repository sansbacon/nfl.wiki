## My Contests page

url: https://www.draftkings.com/mycontests

javascript variable 'contests'

has key 'live' that is a list of contests

	{
		"ContestId":35472423,"ContestName":"NFL $1 Head-to-Head  vs. SportsWiseGuy","BuyInAmount":1.0,"Sport":1,
		"TotalPrizePool":1.8,"PositionsPaid":1,"PaidPositionThresholdPoints":102.8,
		"ContestStartDateEdt":"2016-12-25T16:30:00","ContestStartDate":"2016-12-25T21:30:00Z",
		"ContestEndDateEdt":"2016-12-26T20:30:00","ContestEndDate":"2016-12-27T01:30:00Z","ContestStatus":3,
		"ContestType":
			{
				"ContestTypeId":21,"Sport":1,
				"GameType":{
					"GameTypeId":4,"Name":"Salary Cap - Points"
					},
				"RequiresTeam":true,"SalaryCap":50000,"DefaultTimeRemaining":540.0,"DefaultPlayerTimeRemaining":60,
				"AllowLateSwap":true,"AutomaticPayouts":false,"IsActive":true
			},
		
		"CreatorUserId":109172,"NumberOfEntrants":2, "MaxNumberPlayers":2,"SalariesAvailable":true,
		"DraftGroupId":11927,"IsDirectChallenge":true, "IsGuaranteed":false,"IsFreeroll":false,"TopPayout":1.8,
		"MaxNumberEntries":1,"UserContestId":623351281, "LineupId":1194231213,"ResultsRank":1,
		"TimeRemainingOpp":180,"TotalPointsOpp":95.46,
		"UsernameOpp":"SportsWiseGuy","TeamName":"","PlayerPoints":102.8,"TimeRemaining":240,
		"UserEntries":1,"TokensWon":1.8,"TicketWinnings":0.0,"PrizesWon":0,"AbandonedDirectChallenge":false
	}

You may be interested in the following keys from 'contest':

	ContestId
	ContestName
	ContestStatus (want 3 for live)
	DraftGroupId
	IsDirectChallenge (seems like filter for HTH)
	LineupId
	ResultsRank
	TimeRemaining
	TimeRemainingOpp
	TotalPointsOpp
	UserContestId
	UsernameOpp

