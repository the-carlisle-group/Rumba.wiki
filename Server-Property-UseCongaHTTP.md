## UseCongaHTTP Property

Boolean. Defaults to 0. Setting to 1 makes Conga use its HTTP mode. The takes the main parsing of HTTP messages (where header is, where content is, knowing where one message begins and ends, etc.) away from Rumba and hands it to Conga. Rumba still does the detailed parsing of the header, even thought Conga has this ability.