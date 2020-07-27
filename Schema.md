Account				
id	: 	integer	: 	not null, primary key
account_email	: 	String	: 	not null, indexed, unique
password_digest	: 	string	: 	not null
session_token	: 	string	: 	not null, indexed, unique
created_at	: 	datetime	: 	not null
updated_at	: 	datetime	: 	not null
				
User				
id	: 	integer	: 	not null, primary key
username	: 	string	: 	not null
account_id	: 	integer	: 	not null, foreign key, indexed
created_at	: 	datetime	: 	not null
updated_at	: 	datetime	: 	not null
				
Video				
id	: 	integer	: 	not null, primary key
video_url	: 	string	: 	not null, indexed, unique
title	: 	string	: 	not null
description	: 	text	: 	not null
rating	: 	integer	: 	not null
created_at	: 	datetime	: 	not null
updated_at	: 	datetime	: 	not null
				
category assingment				
id	: 	integer	: 	not null, primary key
video_id	: 	integer	: 	not null, foreign key, indexed
category_id	: 	integer	: 	not null, foreign key, indexed
created_at	: 	datetime	: 	not null
updated_at	: 	datetime	: 	not null
				
category				
id	: 	integer	: 	not null, primary key
category_name	: 	string	: 	not null, indexed, unique
created_at	: 	datetime	: 	not null
updated_at	: 	datetime	: 	not null
				
MyList				
id	: 	integer	: 	not null, primary key
title	: 	string	: 	not null
user_id	: 	integer	: 	not null, foreign key, indexed
video_id	: 	integer	: 	not null, foreign key, indexed
created_at	: 	datetime	: 	not null
updated_at	: 	datetime	: 	not null