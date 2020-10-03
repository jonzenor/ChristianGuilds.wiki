# answers
- submission_id
- question_id
- text

# apps
- id
- org_id
- org_type [ guild | community ]
- title
- description
- visibility [ public | private ]
- promotion_rank

# communities
- id
- name
- description
- owner_id
- role_type [ simple | advanced ]

# community_members
- user_id
- community_id
- position

# contact_settings
- user_id
- topic
- mode

# contact_topics
- id
- name
- category

# games
- id
- name
- genre_id
- status [pending | confirmed | rejected]

# genres
- id
- name
- short_name

# guild_permission_tags
- guild_id
- permission_tag_id

# guilds
- id
- name
- game_id
- owner_id
- server_id [nullable]
- server_name [nullable]
- community_id [nullable]
- role_type [ simple | advanced ]

# guild_members
- guild_id
- user_id
- title
- position

# guild_invites
- id
- code
- community_id
- guild_id

# login_securities
- id
- user_id
- google2fa_enable
- google2fa_secret

# page
- id
- guild_id
- title
- slug
- content

# permission_tags
- id
- name
- color
- context (global, guild, community)

# questions
- id
- app_id
- number
- type [text | dropdown ]
- text

# realms
- id
- name
- game_id
- type (PvE|PvP|Hardcore, etc)

# roles
- id
- name
- color
- context
- context_id

# servers
- id
- realm_id
- name

# submissions
- id
- app_id
- user_id
- name
- status [pending | rejected | accepted]

# users
- id
- name
- email
- email_verified_at
- password

# user_role
- user_id
- role_id

# user_settings
- id
- user_id
- pushover_key