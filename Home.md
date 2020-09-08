# Utility API

**GET** /query_selection/query_selection/

GET parameters:
```json
{
  "query": "",
  "comune": "",
  "class_to": "",
  "checkin": "",
  "subject": "",
  "region": "",
  "poi_activity_from": "",
  "poi_activity_to": "",
  "path_number": "",
  "information": "",
  "shop_enum": "",
  "order": "",
  "path_difficulty": "",
  "info_equipment": "",
  "durata": ""
}
```

Response: 200
```json
{ 
  "results": []
}
```

Response: 404
```json
{ 
  "text": "Sorry, I cannot execute your request." 
}
```

Response: 500
```json
{ 
  "text": "I'm having trouble in executing your request." 
}
```


