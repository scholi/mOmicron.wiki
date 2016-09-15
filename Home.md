Welcome to the mOmicron wiki!

## Quick exemple
`%% Load / parse Omicron Object (slow)`

`Path = 'C:\Users\scholi\Dropbox\XSTMSTS\15 feb 2016'; % change with the correct path to your data`


`o = Omicron(Path); % <- This step is somehow very slow with Matlab and much faster with python.... So run it once only and then play with the data as follow:`


`%% Retrieve STS (fast)`

`[x,y] = o.getSTS(1831,1);`

`plot(x,y)`