/deviceData GET
{
"id":
"online"
"powerstate"
"temp"
"tempset"
"humidity"
"mode"
"fanspeed",
"safefan"
"swing_rl";
"swing_ud"
"healthmode"
}
Header
token: token from app
id: id of device

/deviceData POST
{
"powerstate"
"tempset"
"mode"
"fanspeed",
"swing_rl";
"swing_ud"
"healthmode"
}
Header
token: token from app
id: id of device

/listDevices GET
[
{
"id",
"name"
},
{
"id",
"name"
}
]
Header
token: token from app
