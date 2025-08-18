---
layout: default
title: Packet Types
---

# General Events

- [GW_L5_MSG](#gw_l5_msg) cbDispatchL5Message (module transport)
- [GW_L5_ADDTP](#gw_l5_addtp) cbDispatchL5AddTP (module transport)
- [GW_L5_REMTP](#gw_l5_remtp) cbDispatchL5RemoveTP (module transport)
- [R_SH_ID](#r_sh_id) cbReceiveShardId (IService?)
- [CT_LRC](#ct_lrc) cbTCReceiveOtherSideClass (transport?)
- [CT_MSG](#ct_msg) cbTCReceiveMessage (transport?)


- [PONG](#pong) Ping (flood, frontend, gpm, player)
- [POS](#pos) Position Update (flood, frontend, gpm, player)
- [ACK_POS](#ack_pos) Acknowledge Position (flood, player)
- [VISION](#vision) Vision Update (frontend)
- [ACK_VISION](#ack_vision) Acknowledge Vision (gpm)
- [PING](#ping) Ping (ping)
- [CHAT](#chat) Chat Message (chat)
- [INFO](#info) Information Message (admin)
- [GET_VIEW](#get_view) Get View (admin)
- [STOPS](#stops) Stop Service (admin)
- [EXEC_COMMAND](#exec_command) Execute Command (admin)
- [ADMIN_PING](#admin_ping) Admin Ping (admin)
- [SID](#sid) Service ID (admin_executor)
- [ADMIN_PONG](#admin_pong) Admin Pong (admin_executor)
- [VIEW](#view) View (admin_executor, admin)
- [ADMIN_EMAIL](#admin_email) Admin Email (admin_executor, admin)
- [GRAPH_UPDATE](#graph_update) Graph Update (admin_executor, admin)
- [SR](#sr) Service Ready (admin_executor)
- [AES_INFO](#aes_info) AES Information (admin_executor)
- [REJECTED](#rejected) Rejected (admin_executor)
- [AES_GET_VIEW](#aes_get_view) AES Get View (admin_executor)
- [REGISTER_AES](#register_aes) Register AES (admin_executor)
- [CREATE_INDOOR_UNIT](#create_indoor_unit) Create Indoor Unit (gpm)
- [ENTITY_TELEPORTATION](#entity_teleportation) Entity Teleportation (gpm)
- [ACQUIRE_CONTROL](#acquire_control) Acquire Control (gpm)
- [LEAVE_CONTROL](#leave_control) Leave Control (gpm)
- [SET_PLAYER_FLAGS](#set_player_flags) Set Player Flags (gpm)
- [CLIENT:STRING:CHAT](#client_string_chat) (ios)
- [CLIENT:STRING:CHAT_TEAM](#client_string_chat_team) (ios)
- [CLIENT:STRING:TELL](#client_string_tell) (ios)
- [CLIENT:STRING:FILTER](#client_string_filter) (ios)
- [CLIENT:STRING:CHAT_MODE](#client_string_chat_mode) (ios)
- [CLIENT:STRING:AFK_TXT](#client_string_afk_txt) (ios)
- [STATIC_STRING](#static_string) (ios)
- [CHAT_MESSAGE](#chat_message) (ios)
- [CHARACTER_NAME](#character_name) (ios)
- [CHARACTER_NAME_ID](#character_name_id) (ios)
- [CHARACTER_NAME_LANG](#character_name_lang) (ios)
- [CHARACTER_EVENT_FACTION](#character_event_faction) (ios)
- [ADD_GROUP](#add_group) (ios)
- [ADD_NAMED_GROUP](#add_named_group) (ios)
- [REMOVE_GROUP](#remove_group) (ios)
- [ADD_TO_GROUP](#add_to_group) (ios)
- [REMOVE_FROM_GROUP](#remove_from_group) (ios)
- [CHAT](#chat) (ios)
- [NPC_CHAT](#npc_chat) (ios)
- [NPC_CHAT_PARAM](#npc_chat_param) (ios)
- [NPC_TELL](#npc_tell) (ios)
- [GHOST_TELL](#ghost_tell) (ios)
- [NPC_TELL_EX](#npc_tell_ex) (ios)
- [NPC_CHAT_EX](#npc_chat_ex) (ios)
- [NPC_CHAT_SENTENCE](#npc_chat_sentence) (ios)
- [NPC_CHAT_SENTENCE_CHANNEL](#npc_chat_sentence_channel) (ios)
- [NPC_CHAT_SENTENCE_EX](#npc_chat_sentence_ex) (ios)
- [GROUP_DYN_STRING](#group_dyn_string) (ios)
- [PHRASE](#phrase) (ios)
- [PHRASE_DEBUG](#phrase_debug) (ios)
- [PHRASE_USER](#phrase_user) (ios)
- [PHRASE_USER_DEBUG](#phrase_user_debug) (ios)
- [BROADCAST_SYSTEM_PHRASE](#broadcast_system_phrase) (ios)
- [BROADCAST_SYSTEM_PHRASE_DEBUG](#broadcast_system_phrase_debug) (ios)
- [STORE_STRING](#store_string) (ios)
- [GET_STRING](#get_string) (ios)
- [RETR_ENTITY_NAMES](#retr_entity_names) (ios)
- [USER_LANGUAGE](#user_language) (ios)
- [REMOVE_USER_LANGUAGE](#remove_user_language) (ios)
- [IGNORE_TELL_MODE](#ignore_tell_mode) (ios)
- [IGNORE](#ignore) (ios)
- [UNIGNORE](#unignore) (ios)
- [UNIGNORE_ALL](#unignore_all) (ios)
- [MUTE_PLAYER](#mute_player) (ios)
- [UNIVERSE_MODE](#universe_mode) (ios)
- [MUTE_UNIVERSE](#mute_universe) (ios)
- [EMOTE_CROWD](#emote_crowd) (ios)
- [EMOTE_PLAYER](#emote_player) (ios)
- [CUSTOM_EMOTE](#custom_emote) (ios)
- [SET_PHRASE](#set_phrase) (ios)
- [SET_PHRASE_LANG](#set_phrase_lang) (ios)
- [UPDATE_AIALIAS](#update_aialias) (ios)
- [DYN_CHAT:ADD_CHAN](#dyn_chat_add_chan) (ios)
- [DYN_CHAT:REMOVE_CHAN](#dyn_chat_remove_chan) (ios)
- [DYN_CHAT:ADD_SESSION](#dyn_chat_add_session) (ios)
- [DYN_CHAT:ADD_SESSION_WITH_NAME](#dyn_chat_add_session_with_name) (ios)
- [DYN_CHAT:REMOVE_SESSION](#dyn_chat_remove_session) (ios)
- [DYN_CHAT:REMOVE_SESSION_WITH_NAME](#dyn_chat_remove_session_with_name) (ios)
- [DYN_CHAT:SET_WRITE_RIGHT](#dyn_chat_set_write_right) (ios)
- [DYN_CHAT:RESET](#dyn_chat_reset) (ios)
- [DYN_CHAT:SET_HISTORIC_SIZE](#dyn_chat_set_historic_size) (ios)
- [DYN_CHAT:SERVICE_CHAT](#dyn_chat_service_chat) (ios)
- [DYN_CHAT:SERVICE_TELL](#dyn_chat_service_tell) (ios)
- [DYN_CHAT:SET_HIDE_BUBBLE](#dyn_chat_set_hide_bubble) (ios)
- [REQUEST_DSR](#request_dsr) (ios)


# Mail Events
- [OPEN_SESSION](#open_session) Open Mail Session (mail)
- [CLOSE_SESSION](#close_session) Close Mail Session (mail)
- [REMOVE_USER](#remove_user) Remove User (mail)
- [REMOVE_GUILD](#remove_guild) Remove Guild (mail)
- [CHANGE_UNAME](#change_uname) Change User Name (mail)
- [SDB:INIT](#sdb_init) Init (mail)
- [SDB:CREATE_VALUE](#sdb_create_value) Create Value (mail)
- [SDB:CREATE_TABLE](#sdb_create_table) Create Table (mail)
- [SDB:VALUE_SET](#sdb_value_set) Value Set (mail)
- [SDB:VALUE_ADD](#sdb_value_add) Value Add (mail)
- [SDB:TABLE_PLAYER_ADD](#sdb_table_player_add) Table Player Add (mail)
- [SDB:TABLE_PLAYER_SET](#sdb_table_player_set) Table Player Set (mail)
- [SDB:TABLE_GUILD_ADD](#sdb_table_guild_add) Table Guild Add (mail)
- [SDB:TABLE_GUILD_SET](#sdb_table_guild_set) Table Guild Set (mail)
- [SDB:REMOVE_NODE](#sdb_remove_node) Remove Node (mail)
- [SDB:REMOVE_PLAYER](#sdb_remove_player) Remove Player (mail)
- [SDB:REMOVE_GUILD](#sdb_remove_guild) Remove Guild (mail)
- [MAIL_NOTIF](#mail_notif) Mail Notification (mail)

# Testing Tool Events
- [ACTOR_START_STATE](#actor_start_state) Actor Start State (testing_tool)
	- [TTS_REPORT_ACTOR_DEAD](#tts_report_actor_dead) Report Actor Dead (testing_tool)
	- [TTS_LOG_REPORT](#tts_log_report) Log Report (testing_tool)

# Login Events

- [VLP](#vlp) Verify Login Password
- [CS](#cs) Choose Shard (login, welcome)
- [SCS](#scs) Shard Choose Shard Failure Response (login, welcome)
- [DC](#dc) Disconnect (login, welcome)
- [FAILED](#failed) Login Failed (welcome)
- [CC](#cc) ClientConnected (login, welcome)
- [RPC](#rpc) Removed Pending Cookie (welcome)
- [FEPA](#fepa) PatchAddress (welcome)
- [NBPLAYERS](#nbplayers) Number of Players (welcome)
- [NBPLAYERS2](#nbplayers2) Number of Players 2 (welcome)
- [WS_IDENT](#ws_ident) WebSocket Identification (login)
- [REPORT_FS_STATE](#report_fs_state) Report File System State (login)
- [REPORT_NO_PATCH](#report_no_patch) Report No Patch (login)
- [SET_SHARD_OPEN](#set_shard_open) Set Shard Open (login, welcome)
- [RESTORE_SHARD_OPEN](#restore_shard_open) Restore Shard Open (welcome)

# Backup Events

- [bs_file](#bs_file) File (backup)
- [BS_FILE_CLASS](#bs_file_class) File Class (backup)
- [APPEND](#append) Append (backup)
- [BS_PONG](#bs_pong) Backup Pong (backup)
- [SAVE_FILE](#save_file) Save File (backup)
- [LOAD_FILE](#load_file) Load File (backup)
- [APPEND_FILE](#append_file) Append File (backup)
- [APPEND_FILE_CHECK](#append_file_check) Append File Check (backup)
- [SAVE_CHECK_FILE](#save_check_file) Save Check File (backup)
- [DELETE_FILE](#delete_file) Delete File (backup)
- [DELETE_FILE_NO_BACKUP](#delete_file_no_backup) Delete File No Backup (backup)
- [GET_FILE_CLASS](#get_file_class) Get File Class (backup)
- [APPEND](#append) Append (backup)
- [BS_PING](#bs_ping) Backup Ping (backup)

# Mirror Events

- [RAP](#rap) Receive SMId To Access Property Segment (mirror)
- [RG](#rg) Receive Ranges For Entity Type (mirror)
- [ATE](#ate) Add Entity Tracker (mirror)
- [ATP](#atp) Add Prop Tracker (mirror)
- [ACKATE](#ackate) Acknowledge Add Entity Tracker (mirror)
- [ACKATP](#ackatp) Acknowledge Add Prop Tracker (mirror)
- [RT](#rt) Release Trackers (mirror)
- [MIRO](#miro) All Mirrors Online (mirror)
- [SMIRUB](#smirub) Service Has Mirror Ready Broadcast (mirror)
- [SMIRUR](#smirur) Service Has Mirror Ready Reply (mirror)
- [UMM](#umm) Update Mirror And Receive Messages (mirror)
- [LOP](#lop) Apply List Of Other Properties (mirror)
- [AOP](#aop) Add List Of Other Properties (mirror)
- [SC_EI](#sc_ei) Scan And Resync Entities Except Ignored (mirror)
- [DATASETS](#datasets) Declare Data Sets (mirror)
- [AP](#ap) Allocate Property (mirror)
- [DET](#det) Declare Entity Type Owner (mirror)
- [RG](#rg) Give Range (mirror)
<!-- DRG commented out, not available -->
- [SDSE](#sdse) Receive Data Set Entities Subscription (mirror)
- [SPROP](#sprop) Receive Property Subscription (mirror)
- [SYNC_MS](#sync_ms) Receive Sync MS (mirror)
- [SYNCMI](#syncmi) Receive Sync Mi (mirror)
- [SMIRU](#smiru) Service Mirror Up (mirror)
- [FWD_ACKATE](#fwd_ackate) Forward ACKATE (mirror)
- [FWD_ACKATP](#fwd_ackatp) Forward ACKATP (mirror)
- [FWD_ACKATE_FCO](#fwd_ackate_fco) Forward ACKATE FCO (mirror)
- [FWD_ACKATP_FCO](#fwd_ackatp_fco) Forward ACKATP FCO (mirror)
- [TOCK](#tock) Tock (mirror)
- [FWDMSG](#fwdmsg) Message To Forward (mirror)
- [DELTA](#delta) Receive Delta (mirror)
- [MARCS](#marcs) Add/Remove Remote Client Service (mirror)
- [REIR](#reir) Release Entities In Ranges (mirror)
- [TAG_CHG](#tag_chg) Tag Changed (mirror)
- [BIDG_CNTR](#bidg_cntr) Receive Binding Counters By Message (mirror)
- [GOP](#gop) Give Other Properties (mirror)
- [QUIT](#quit) Quit (mirror)

# Tick Events

- [REGISTERED](#registered) Registered (tick)
- [TICK](#tick) Tick (tick)
- [TOCK](#tock) Tock (tick)
- [HALT_TICK](#halt_tick) Halt Tick (tick)
- [RESUME_TICK](#resume_tick) Resume Tick (tick)
- [STEP_TICK](#step_tick) Step And Tick (tick)
- [DISPLAY_TIME](#display_time) Display Time (tick)
- [GRG](#grg) Get Range (tick)
- [RRG](#rrg) Release Range (tick)
- [RARG](#rarg) Reacquire Ranges (tick)

# Monitor Events

- [ADDED_ENTITIES](#added_entities) Added Entities (monitor)
- [RECV_STRING](#recv_string) Receive String (monitor)

# Reference Builder Events
- [RB_GEN_REF](#rb_gen_ref) cbGenerateReference (reference_builder)
- [RB_GEN_DELTA](#rb_gen_delta) cbGenerateDelta (reference_builder)
- [RB_KILL_TASKS](#rb_kill_tasks) cbKillTasks (reference_builder)

# PD Events
- [PD_READY](#pd_ready) PD Service Ready (pd)
- [PD_INIT_FAILED](#pd_init_failed) PD Initialization Failed (pd)
- [PD_FETCH](#pd_fetch) Fetch Data (pd)
- [PD_FETCH_FAILURE](#pd_fetch_failure) Fetch Data Failure (pd)
- [PD_ALLOCS](#pd_allocs) Allocations (pd)
- [PD_ACK_UPD](#pd_ack_upd) Flush Ack Updates (pd)
- [PD_INIT](#pd_init) PD Initialization (pd)
- [PD_UPDATE](#pd_update) PD Update Database (pd)
- [PD_SHEETID_MAPPING](#pd_sheetid_mapping) PD Sheet ID Mapping (pd)
- [RB_TASK_SUCCESS](#rb_task_success) Reference Builder Task Success (pd)
- [RB_TASK_FAILED](#rb_task_failed) Reference Builder Task Failed (pd)
# Dynamic Scenario Events

- [translateAndForward](#translate_and_forward) Translate and Forward (dynamic_scenario)
- [DYN_CHAT:FORWARD](#dyn_chat_forward) Dynamic Chat Forward (dynamic_scenario)
- [DSS_START_ACT](#dss_start_act) DSS Start Act (dynamic_scenario)
- [translateAndForwardArg](#translate_and_forward_arg) Translate and Forward with Argument (dynamic_scenario)
- [SESSION_ACK](#session_ack) Session Acknowledge (dynamic_scenario)
- [EXEC_COMMAND_RESULT](#exec_command_result) Execute Command Result (dynamic_scenario)
- [BOT_DESPAWN_NOTIFICATION](#bot_despawn_notification) Bot Despawn Notification (dynamic_scenario)
- [BOT_DEATH_NOTIFICATION](#bot_death_notification) Bot Death Notification (dynamic_scenario)

# Entity View Events
- [TARGET](#target) Target (entity_view)
- [EVSPOS](#evspos) Entity View Position (entity_view)

# Frontend Events

- [IMPULSION_ID](#impulsion_id) Impulsion ID (frontend)
- [IMPULS_CH_ID](#impuls_ch_id) Impulsion Channel ID (frontend)
- [CDB_IMPULSION](#cdb_impulsion) Impulsion Database (frontend)
- [CDB_MULTI_IMPULSION](#cdb_multi_impulsion) Multi Impulsion Database (frontend)
- [IMPULSION_UID](#impulsion_uid) Impulsion UID (frontend)
- [CL_ID](#cl_id) Map ID to UID (frontend)
- [ENTITY_NAMES](#entity_names) Set Entity Names (frontend)
- [DISCONNECT_CLIENT](#disconnect_client) Disconnect Client (frontend)
- [DISCONNECT_ALL_CLIENTS](#disconnect_all_clients) Disconnect All Clients (frontend)
- [FS_ACCEPT](#fs_accept) Accept Clients (frontend)
- [VISIONS_DELTA_2](#visions_delta_2) Vision Delta 2 (frontend)

# Frontend Test Events

- [DELTA_UPDATE](#delta_update) Delta Update (frontend_test)
- [DELTA_UPDATE_REMOVE](#delta_update_remove) Delta Update Remove (frontend_test)
- [VISIONS_DELTA](#visions_delta) Vision Delta (frontend_test)

# General Utilities Events
- [DYN_CHAT:FORWARD](#dyn_chat_forward) Dynamic Chat Forward (general_utilities)
- [RECV_STRING](#recv_string) Receive String (general_utilities)
- [EXEC_COMMAND_RESULT](#exec_command_result) Execute Command Result (general_utilities)
- [VIEW](#view) View (general_utilities)

# EGS Events

- [CLIENT:CONNECTION:CLIENT_QUIT_REQUEST](#client_connection_client_quit_request) Client Quit Game Request (egs)
- [RET_MAINLAND](#ret_mainland) Client Return To Mainland (egs)
- [STALL_MODE](#stall_mode) Client Stall Mode (egs)

## Chat Events
- [DYN_CHAT:ADD_SERVICE_CHAN](#dyn_chat_add_service_chan) Add Service Channel (egs)
- [DYN_CHAT:SET_HIDE_BUBBLE](#dyn_chat_set_hide_bubble) Set Hide Bubble (egs)
- [DYN_CHAT:SET_UNIVERSAL_CHANNEL](#dyn_chat_set_universal_channel) Set Universal Channel (egs)
- [DYN_CHAT:SET_CHAN_HISTORY](#dyn_chat_set_chan_history) Set Channel History (egs)
- [DYN_CHAT:REMOVE_SERVICE_CHAN](#dyn_chat_remove_service_chan) Remove Service Channel (egs)
- [DYN_CHAT:ADD_CLIENT](#dyn_chat_add_client) Add Client (egs)
- [DYN_CHAT:ADD_SESSION](#dyn_chat_add_session) Add Session (egs)
- [DYN_CHAT:ADD_SESSION_ENTITY](#dyn_chat_add_session_entity) Add Session Entity (egs)
- [DYN_CHAT:REMOVE_SESSION](#dyn_chat_remove_session) Remove Session (egs)
- [DYN_CHAT:REMOVE_SESSION_ENTITY](#dyn_chat_remove_session_entity) Remove Session Entity (egs)

## Dynamic Sheets Events
- [USER_MODELS](#client_dynamic_sheets_user_models) Get User Models (egs)
- [CUSTOM_LOOT_TABLES](#client_dynamic_sheets_custom_loot_tables) Get Custom Loot Tables (egs)
- [DELCUSTOM](#client_dynamic_sheets_delcustom) Delete Custom Data By Prim Alias (egs)

## Entity Manager Events
- [SET_VALUE](#set_value) Set Value (egs)
- [MODIFY_VALUE](#modify_value) Modify Value (egs)
- [TARGET](#target) Target (egs)
- [FIGHTING_TARGET](#fighting_target) Fighting Target (egs)
- [ENTITY_POS](#entity_pos) Entity Position (egs)
<!-- EVENT_REPORTS commented out, not available -->
- [SET_MODE](#set_mode) Set Mode (egs)
- [SET_BEHAVIOUR](#set_behaviour) Set Behaviour (egs)
<!-- DISENGAGE commented out, not available -->
- [ENGAGE](#engage) Engage (egs)
- [DEFAULT_ATTACK](#default_attack) Default Attack (egs)
- [STUN](#stun) Stun (egs)
- [WAKE](#wake) Wake (egs)
<!-- GOD_MODE commented out, not available -->
- [SRC_SPWN_VLD_R](#src_spwn_vld_r) Validate Source Spawn Reply (egs)
- [PLAYER_UNREACHABLE](#player_unreachable) Player Unreachable (egs)

## Guild Manager Events
- [FAME_DELTA](#fame_delta) Fame Delta (egs)

## Easter Egg Events
- [EASTER_EGG_SPAWNED](#easter_egg_spawned) Easter Egg Spawned (egs)

## Outpost Squad Manager Events
- [OUTPOST_SQUAD_CREATED](#outpost_squad_created) Outpost Squad Created (egs)
- [OUTPOST_SQUAD_SPAWNED](#outpost_squad_spawned) Outpost Squad Spawned (egs)
- [OUTPOST_SQUAD_DESPAWNED](#outpost_squad_despawned) Outpost Squad Despawned (egs)
- [OUTPOST_SQUAD_DIED](#outpost_squad_died) Outpost Squad Died (egs)
- [OUTPOST_SQUAD_LEADER_DIED](#outpost_squad_leader_died) Outpost Squad Leader Died (egs)

## Phrase Manager Events
- [REGISTER_EVENT_REPORTS](#register_event_reports) Register Event Reports (egs)
- [REGISTER_AI_EVENT_REPORTS](#register_ai_event_reports) Register AI Event Reports (egs)
- [UNREGISTER_EVENT_REPORTS](#unregister_event_reports) Unregister Event Reports (egs)
- [UNREGISTER_AI_EVENT_REPORTS](#unregister_ai_event_reports) Unregister AI Event Reports (egs)
- [DISENGAGE_NOTIFICATION](#disengage_notification) Disengage Notification (egs)
- [DISENGAGE](#disengage) Disengage (egs)

# Sabrina AI Events
- [REGISTER_AI_EVENT_REPORTS](#register_ai_event_reports) Register AI Event Reports (sabrina_ai)
- [UNREGISTER_AI_EVENT_REPORTS](#unregister_ai_event_reports) Unregister AI Event Reports (sabrina_ai)

## Player Manager Events
- [STORE_STRING_RESULT](#store_string_result) Store String Result (egs)
- [CL_CONNECT](#cl_connect) Client Connection (egs)
- [CL_DISCONNECT](#cl_disconnect) Client Disconnection (egs)
- [RDY](#rdy) Client Ready (egs)
- [SELECT_CHAR](#select_char) Select Character (egs)
- [CHECK_NAME](#check_name) Check Name (egs)
- [CREATE_CHAR](#create_char) Create Character (egs)
- [CLIENT:CONNECTION:DELETE_CHAR](#client_connection_delete_char) Delete Character (egs)
- [ITEM_DROP](#item_drop) Item Drop (egs)
- [ITEM_PICK_UP](#item_pick_up) Item Pick Up (egs)
- [ITEM_CLOSE_PICK_UP](#item_close_pick_up) Item Close Pick Up (egs)
- [ITEM_SWAP](#item_swap) Item Swap (egs)
- [PACK_ANIMAL_COMMAND](#pack_animal_command) Pack Animal Command (egs)
- [TRADE_BUY_SOMETHING](#trade_buy_something) Trade Buy Something (egs)
- [JOIN_TEAM](#join_team) Join Team (egs)
- [LEAVE_TEAM](#leave_team) Leave Team (egs)
- [JOIN_TEAM_PROPOSAL](#join_team_proposal) Join Team Proposal (egs)
- [JOIN_TEAM_DECLINE](#join_team_decline) Join Team Decline (egs)
- [KICK_TEAMMATE](#kick_teammate) Kick Teammate (egs)
- [HARVEST](#harvest) Harvest (egs)
- [HARVEST_CLOSE](#harvest_close) Harvest Close (egs)
- [ADD_SURVIVE_PACT](#add_survive_pact) Add Survive Pact (egs)
- [EXCHANGE_PROPOSAL](#exchange_proposal) Exchange Proposal (egs)
- [EXCHANGE_ACCEPT_INVITATION](#exchange_accept_invitation) Exchange Accept Invitation (egs)
- [EXCHANGE_DECLINE_INVITATION](#exchange_decline_invitation) Exchange Decline Invitation (egs)
- [EXCHANGE_ACCEPT](#exchange_accept) Exchange Accept (egs)
- [EXCHANGE_END](#exchange_end) Exchange End (egs)
- [EXCHANGE_SEEDS](#exchange_seeds) Exchange Seeds (egs)
- [SET_PLAYER_WEATHER](#set_player_weather) Set Player Weather (egs)
- [SET_PLAYER_SEASON](#set_player_season) Set Player Season (egs)
- [TELEPORT_PLAYER](#teleport_player) Teleport Player (egs)
- [SET_CHAR_AIINSTANCE](#set_char_aiinstance) Set Character AI Instance (egs)

- [TRIGGER_WEBIG](#trigger_webig) Trigger Webig (egs)
#endif

## Building Manager Events
- [PTRIG_IN](#ptrig_in) cbLiftIn (egs)
- [PTRIG_OUT](#ptrig_out) cbLiftOut (egs)
## Creature Manager Events
- [TGenNpcDescMsg](#tgen_npc_desc_msg) genNpcDescCb (egs)

## Zone Manager Events
- [SET_ZONE_STATE](#client_zone_manager_set_zone_state) Set Zone State (egs)
## Item Events
- [CLIENT:ITEM:DROP](#client_item_drop) Client Item Drop (egs)
- [CLIENT:ITEM:PICK_UP_CLOSE](#client_item_pick_up_close) Client Item Pick Up Close (egs)
- [CLIENT:ITEM:SWAP](#client_item_swap) Client Item Swap (egs)
- [CLIENT:ITEM:HARVEST](#client_item_harvest) Client Item Harvest (egs)
- [CLIENT:ITEM:HARVEST_CLOSE](#client_item_harvest_close) Client Item Harvest Close (egs)
- [CLIENT:ITEM:DESTROY](#client_item_destroy) Client Item Destroy (egs)
- [CLIENT:ITEM:EQUIP](#client_item_equip) Client Item Equip (egs)
- [CLIENT:ITEM:UNEQUIP](#client_item_unequip) Client Item Unequip (egs)
- [CLIENT:ITEM:TEMP_TO_BAG](#client_item_temp_to_bag) Client Item Temp To Bag (egs)
- [CLIENT:ITEM:ALL_TEMP](#client_item_all_temp) Client Item All Temp (egs)
- [CLIENT:ITEM:NO_TEMP](#client_item_no_temp) Client Item No Temp (egs)
- [CLIENT:ITEM:ENCHANT](#client_item_enchant) Client Item Enchant (egs)
- [CLIENT:ITEM:USE_ITEM](#client_item_use_item) Client Item Use Item (egs)
- [CLIENT:ITEM:STOP_USE_XP_CAT](#client_item_stop_use_xp_cat) Client Item Stop Use XP Cat (egs)
- [CLIENT:ITEM:LOCK](#client_item_lock) Client Item Lock (egs)
- [CLIENT:ITEM:WRITE](#client_item_write) Client Item Write (egs)

- [CLIENT:ITEM_INFO:GET](#client_item_info_get) Client Item Infos (egs)
- [CLIENT:MISSION_PREREQ:GET](#client_mission_prereq_get) Client Mission Prereq (egs)
- [CLIENT:HARVEST:DEPOSIT](#client_harvest_deposit) Client Harvest Deposit (egs)

## Phrase Events
- [CLIENT:PHRASE:MEMORIZE](#client_phrase_memorize) Client Phrase Memorize (egs)
- [CLIENT:PHRASE:FORGET](#client_phrase_forget) Client Phrase Forget (egs)
- [CLIENT:PHRASE:LEARN](#client_phrase_learn) Client Phrase Learn (egs)
- [CLIENT:PHRASE:DELETE](#client_phrase_delete) Client Phrase Delete (egs)
- [CLIENT:PHRASE:EXECUTE](#client_phrase_execute) Client Phrase Execute (egs)
- [CLIENT:PHRASE:EXECUTE_CYCLIC](#client_phrase_execute_cyclic) Client Phrase Execute Cyclic (egs)
- [CLIENT:PHRASE:EXECUTE_FABER](#client_phrase_execute_faber) Client Phrase Execute Faber (egs)
- [CLIENT:PHRASE:BUY](#client_phrase_buy) Client Phrase Buy By Index (egs)
- [CLIENT:PHRASE:BUY_SHEET](#client_phrase_buy_sheet) Client Phrase Buy By Sheet (egs)
- [CLIENT:PHRASE:CANCEL_TOP](#client_phrase_cancel_top) Client Phrase Cancel Top (egs)
- [CLIENT:PHRASE:CANCEL_ALL](#client_phrase_cancel_all) Client Phrase Cancel All (egs)
- [CLIENT:PHRASE:CRISTALIZE](#client_phrase_cristalize) Client Phrase Cristalize (egs)

## Combat Events
- [CLIENT:COMBAT:ENGAGE](#client_combat_engage) Client Combat Engage (egs)
- [CLIENT:COMBAT:DISENGAGE](#client_combat_disengage) Client Combat Disengage (egs)
- [CLIENT:COMBAT:DEFAULT_ATTACK](#client_combat_default_attack) Client Combat Default Attack (egs)
- [CLIENT:COMBAT:VALIDATE_MELEE](#client_combat_validate_melee) Validate Melee Combat (egs)
- [CLIENT:COMBAT:PARRY](#client_combat_parry) Client Combat Parry (egs)
- [CLIENT:COMBAT:DODGE](#client_combat_dodge) Client Combat Dodge (egs)
- [CLIENT:COMBAT:PROTECTED_SLOT](#client_combat_protected_slot) Client Combat Protected Slot (egs)

## Team Events
- [CLIENT:TEAM:LEAVE](#client_team_leave) Client Team Leave (egs)
- [CLIENT:TEAM:JOIN](#client_team_join) Client Team Join (egs)
- [CLIENT:TEAM:KICK](#client_team_kick) Client Team Kick (egs)
- [CLIENT:TEAM:JOIN_PROPOSAL](#client_team_join_proposal) Client Team Join Proposal (egs)
- [CLIENT:TEAM:JOIN_PROPOSAL_DECLINE](#client_team_join_proposal_decline) Client Team Join Proposal Decline (egs)
- [CLIENT:TEAM:SET_SUCCESSOR](#client_team_set_successor) Client Team Set Successor (egs)
- [CLIENT:TEAM:SHARE_VALID_ITEM](#client_team_share_valid_item) Client Team Share Valid Item (egs)
- [CLIENT:TEAM:SHARE_INVALID_ITEM](#client_team_share_invalid_item) Client Team Share Invalid Item (egs)
- [CLIENT:TEAM:SHARE_VALID](#client_team_share_valid) Client Team Share Valid (egs)
- [CLIENT:TEAM:CONTACT_ADD](#client_team_contact_add) Add To Contact List (egs)
- [CLIENT:TEAM:CONTACT_DEL](#client_team_contact_del) Remove From Contact List (egs)
- [CLIENT:TEAM:CONTACT_MOVE](#client_team_contact_move) Move In Contact Lists (egs)

## Teleport Events
<!-- CLIENT:TP:BOT and CLIENT:TP:WANTED commented out, not available -->
- [CLIENT:TP:ACK](#client_tp_ack) Client TP Ack (egs)
<!-- CLIENT:TP:RESPAWN commented out, not available -->

## Animals Events
<!-- CLIENT:ANIMALS:DISBAND_CONVOY commented out, not available -->
- [CLIENT:ANIMALS:BEAST](#client_animals_beast) Client Animals Beast (egs)
<!-- CLIENT:ANIMALS:MOUNT and CLIENT:ANIMALS:UNSEAT commented out, not available -->

## Exchange Events
- [CLIENT:EXCHANGE:PROPOSAL](#client_exchange_proposal) Client Exchange Proposal (egs)
- [CLIENT:EXCHANGE:ACCEPT_INVITATION](#client_exchange_accept_invitation) Client Exchange Accept Invitation (egs)
- [CLIENT:EXCHANGE:DECLINE_INVITATION](#client_exchange_decline_invitation) Client Exchange Decline Invitation (egs)
- [CLIENT:EXCHANGE:SEEDS](#client_exchange_seeds) Client Exchange Seeds (egs)
- [CLIENT:EXCHANGE:END](#client_exchange_end) Client Exchange End (egs)
- [CLIENT:EXCHANGE:VALIDATE](#client_exchange_validate) Client Exchange Validate (egs)
- [CLIENT:EXCHANGE:INVALIDATE](#client_exchange_invalidate) Client Exchange Invalidate (egs)
- [CLIENT:EXCHANGE:ADD](#client_exchange_add) Client Exchange Add (egs)
- [CLIENT:EXCHANGE:REMOVE](#client_exchange_remove) Client Exchange Remove (egs)

## Command Events
- [CLIENT:COMMAND:EMOTE](#client_command_emote) Send Emote (egs)
- [CLIENT:COMMAND:CUSTOM_EMOTE](#client_command_custom_emote) Send Custom Emote (egs)
- [CLIENT:COMMAND:WHERE](#client_command_where) Send Where (egs)
- [CLIENT:COMMAND:ADMIN](#client_command_admin) Admin Command (egs)
- [CLIENT:COMMAND:ADMIN_OFFLINE](#client_command_admin_offline) Admin Offline Command (egs)
- [CLIENT:COMMAND:REMOTE_ADMIN_ANSWER](#client_command_remote_admin_answer) Remote Admin Answer (egs)
- [CLIENT:COMMAND:SIT](#client_command_sit) Sit Command (egs)
- [CLIENT:COMMAND:AFK](#client_command_afk) AFK Command (egs)
- [CLIENT:COMMAND:RANDOM](#client_command_random) Roll Dice (egs)
- [CLIENT:COMMAND:GUILDMOTD](#client_command_guildmotd) Guild MOTD (egs)

<!-- All commented CLIENT:CHEAT:* commands now use CLIENT:COMMAND:ADMIN -->

## Debug Events
- [CLIENT:DEBUG:WHERE](#client_debug_where) Debug Where (egs)
- [CLIENT:DEBUG:WHO](#client_debug_who) Debug Who (egs)
- [CLIENT:DEBUG:PING](#client_debug_ping) Debug Ping (egs)

## BotChat Events
- [CLIENT:BOTCHAT:START_CHOOSE_MISSION](#client_botchat_start_choose_mission) BotChat Choose Static Mission (egs)
- [CLIENT:BOTCHAT:NEXT_PAGE_MISSION](#client_botchat_next_page_mission) BotChat Next Mission Page (egs)
- [CLIENT:BOTCHAT:PICK_MISSION](#client_botchat_pick_mission) BotChat Pick Static Mission (egs)
- [CLIENT:BOTCHAT:CONTINUE_MISSION](#client_botchat_continue_mission) Continue Mission (egs)
- [CLIENT:BOTCHAT:VALIDATE_PLAYER_GIFT](#client_botchat_validate_player_gift) Validate Mission Gift (egs)
- [CLIENT:BOTCHAT:START_TRADE_ITEM](#client_botchat_start_trade_item) Start Trade Item (egs)
- [CLIENT:BOTCHAT:START_TRADE_TELEPORT](#client_botchat_start_trade_teleport) Start Trade Teleport (egs)
- [CLIENT:BOTCHAT:START_TRADE_FACTION](#client_botchat_start_trade_faction) Start Trade Faction (egs)
- [CLIENT:BOTCHAT:START_TRADE_GUILD_OPTIONS](#client_botchat_start_trade_guild_options) Start Trade Guild Options (egs)
- [CLIENT:BOTCHAT:BUY_GUILD_OPTION](#client_botchat_buy_guild_option) Buy Guild Options (egs)
- [CLIENT:BOTCHAT:START_GUILD_RESEARCH](#client_botchat_start_guild_research) Start Guild Research (egs)
<!-- CLIENT:BOTCHAT:START_TRADE_SKILL and CLIENT:BOTCHAT:START_TRADE_PACT commented out, not available -->
- [CLIENT:BOTCHAT:START_TRADE_ACTION](#client_botchat_start_trade_action) Start Trade Action (egs)
- [CLIENT:BOTCHAT:SET_FILTERS](#client_botchat_set_filters) Set Filters (egs)
- [CLIENT:BOTCHAT:NEXT_PAGE_ITEM](#client_botchat_next_page_item) Trade Next Page (egs)
- [CLIENT:BOTCHAT:BUY](#client_botchat_buy) Trade Buy (egs)
- [CLIENT:BOTCHAT:DESTROY_ITEM](#client_botchat_destroy_item) Trade Destroy (egs)
- [CLIENT:BOTCHAT:SELL](#client_botchat_sell) Trade Sell (egs)
- [CLIENT:BOTCHAT:REFRESH_TRADE_LIST](#client_botchat_refresh_trade_list) Refresh Trade List (egs)
- [CLIENT:BOTCHAT:START_CREATE_GUILD](#client_botchat_start_create_guild) Start Guild Creation (egs)
- [CLIENT:BOTCHAT:END](#client_botchat_end) BotChat End (egs)
- [CLIENT:BOTCHAT:END_GIFT](#client_botchat_end_gift) BotChat End Gift (egs)
- [CLIENT:BOTCHAT:DYNCHAT_SEND](#client_botchat_dynchat_send) DynChat Send (egs)

## Journal Events
- [CLIENT:JOURNAL:MISSION_ABANDON](#client_journal_mission_abandon) Abandon Mission (egs)
- [CLIENT:JOURNAL:GROUP_MISSION_ABANDON](#client_journal_group_mission_abandon) Group Abandon Mission (egs)

## Guild Events
- [CLIENT:GUILD:CREATE](#client_guild_create) Guild Create (egs)
- [CLIENT:GUILD:INVITATION](#client_guild_invitation) Guild Join Invitation (egs)
- [CLIENT:GUILD:ACCEPT_INVITATION](#client_guild_accept_invitation) Accept Guild Join Invitation (egs)
- [CLIENT:GUILD:REFUSE_INVITATION](#client_guild_refuse_invitation) Refuse Guild Join Invitation (egs)
- [CLIENT:GUILD:SET_GRADE](#client_guild_set_grade) Set Guild Grade (egs)
- [CLIENT:GUILD:KICK_MEMBER](#client_guild_kick_member) Kick Guild Member (egs)
- [CLIENT:GUILD:QUIT](#client_guild_quit) Guild Quit (egs)
- [CLIENT:GUILD:TELEPORT](#client_guild_teleport) Guild Lift Teleport (egs)
- [CLIENT:GUILD:FIRST_ASCENSOR_PAGE](#client_guild_first_ascensor_page) Guild Lift Dest Asked (egs)
- [CLIENT:GUILD:NEXT_ASCENSOR_PAGE](#client_guild_next_ascensor_page) Guild Lift Next Page (egs)
- [CLIENT:GUILD:SET_PLAYER_TITLE](#client_guild_set_player_title) Set Character Title (egs)
<!-- CLIENT:GUILD:BAG_TO_GUILD and CLIENT:GUILD:GUILD_TO_BAG commented out, not available -->
- [CLIENT:GUILD:PUT_MONEY](#client_guild_put_money) Guild Put Money (egs)
- [CLIENT:GUILD:TAKE_MONEY](#client_guild_take_money) Guild Take Money (egs)
- [CLIENT:GUILD:ITEM_ACCESS](#client_guild_item_access) Guild Item Access (egs)

## Outpost Events
- [CLIENT:OUTPOST:SET_SQUAD](#client_outpost_set_squad) Outpost Set Squad (egs)
- [CLIENT:OUTPOST:SET_SQUAD_SPAWN](#client_outpost_set_squad_spawn) Outpost Set Squad Spawn Zone (egs)
- [CLIENT:OUTPOST:INSERT_SQUAD](#client_outpost_insert_squad) Outpost Insert Squad (egs)
- [CLIENT:OUTPOST:REMOVE_SQUAD](#client_outpost_remove_squad) Outpost Remove Squad (egs)
- [CLIENT:OUTPOST:SET_SQUAD_CAPITAL](#client_outpost_set_squad_capital) Outpost Set Expense Limit (egs)
<!-- CLIENT:OUTPOST:BUY_BUILDING and CLIENT:OUTPOST:DESTROY_BUILDING commented out, not available -->
- [CLIENT:OUTPOST:SIDE_CHOSEN](#client_outpost_side_chosen) Outpost Side Chosen (egs)
- [CLIENT:OUTPOST:SELECT](#client_outpost_select) Outpost Select (egs)
- [CLIENT:OUTPOST:UNSELECT](#client_outpost_unselect) Outpost Unselect (egs)
- [CLIENT:OUTPOST:DECLARE_WAR_START](#client_outpost_declare_war_start) Outpost War Start (egs)
- [CLIENT:OUTPOST:DECLARE_WAR_VALIDATE](#client_outpost_declare_war_validate) Outpost War Validate (egs)
- [CLIENT:OUTPOST:GIVEUP_OUTPOST](#client_outpost_giveup_outpost) Outpost Giveup (egs)
- [CLIENT:OUTPOST:BANISH_PLAYER](#client_outpost_banish_player) Outpost Banish Player (egs)
- [CLIENT:OUTPOST:BANISH_GUILD](#client_outpost_banish_guild) Outpost Banish Guild (egs)
- [CLIENT:OUTPOST:SET_DEF_PERIOD](#client_outpost_set_def_period) Outpost Set Defense Period (egs)

## Death Events
- [CLIENT:DEATH:ASK_RESPAWN](#client_death_ask_respawn) Ask Respawn (egs)

## Target Events
- [CLIENT:TARGET:COMPASS_DYNAMIC](#client_target_compass_dynamic) Compass Enable Dynamic (egs)
- [CLIENT:TARGET:COMPASS_NOT_DYNAMIC](#client_target_compass_not_dynamic) Compass Disable Dynamic (egs)

## Duel Events
- [CLIENT:DUEL:ASK](#client_duel_ask) Duel Asked (egs)
- [CLIENT:DUEL:ACCEPT](#client_duel_accept) Duel Accept (egs)
- [CLIENT:DUEL:REFUSE](#client_duel_refuse) Duel Refuse (egs)
- [CLIENT:DUEL:ABANDON](#client_duel_abandon) Duel Abandon (egs)

## PvP Challenge Events
- [CLIENT:PVP_CHALLENGE:ASK](#client_pvp_challenge_ask) PvP Challenge Ask (egs)
- [CLIENT:PVP_CHALLENGE:ACCEPT](#client_pvp_challenge_accept) PvP Challenge Accept (egs)
- [CLIENT:PVP_CHALLENGE:REFUSE](#client_pvp_challenge_refuse) PvP Challenge Refuse (egs)
- [CLIENT:PVP_CHALLENGE:ABANDON](#client_pvp_challenge_abandon) PvP Challenge Abandon (egs)

<!-- CLIENT:PVP_VERSUS:CLAN commented out, not available -->
- [CLIENT:PVP:PVP_TAG](#client_pvp_pvp_tag) PvP Set Tag (egs)
- [CLIENT:PVP:SET_NEUTRAL_ALLEGIANCE](#client_pvp_set_neutral_allegiance) PvP Set Neutral Allegiance (egs)
- [CLIENT:PVP:SET_NEUTRAL_ALLEGIANCE_GUILD](#client_pvp_set_neutral_allegiance_guild) PvP Set Neutral Allegiance Guild (egs)

## Mission Events
- [CLIENT:MISSION:ENTER_CRITICAL](#client_mission_enter_critical) Mission Enter Critical (egs)
- [CLIENT:MISSION:WAKE](#client_mission_wake) Mission Wake (egs)
- [CLIENT:MISSION:GROUP_WAKE](#client_mission_group_wake) Mission Group Wake (egs)
<!-- CLIENT:EVENT:SET_ITEM_CUSTOM_TEXT moved to ITEM:WRITE -->

## Totem Events
- [CLIENT:TOTEM:BUILD](#client_totem_build) Totem Build (egs)

## DM Gift Events
- [CLIENT:DM_GIFT:BEGIN](#client_dm_gift_begin) DM Gift Begin (egs)
- [CLIENT:DM_GIFT:VALIDATE](#client_dm_gift_validate) DM Gift Validate (egs)

## Ring Mission Events
- [CLIENT:RING_MISSION:MISSION_RING_SELECT](#client_ring_mission_mission_ring_select) Ring Mission Select Action (egs)

## NPC Icon Events
- [CLIENT:NPC_ICON:GET_DESC](#client_npc_icon_get_desc) Get NPC Icon Desc (egs)

# AI Events
- [CLIENT:TARGET:FOLLOW](#client_target_follow) Client Target Follow (ai)
- [CLIENT:TARGET:NO_FOLLOW](#client_target_no_follow) Client Target No Follow (ai)
- [KAMI_IMPACT](#kami_impact) Kami Impact (ai)
- [ADDED_ENTITIES](#added_entities) Add Entities (ai)
- [SRC_SPWN_VLD](#src_spwn_vld) Validate Source Spawn (ai)
- [S_SRC_SPWN_VLD](#s_src_spwn_vld) Validate Simple Source Spawn (ai)
- [R2_GOLIVE](#r2_golive) Go Live (ai)
- [R2_STOPLIVE](#r2_stoplive) Stop Live (ai)
- [R2_STARTINSTANCE](#r2_startinstance) Start Instance (ai)
- [R2_NPC_BOT_SCRIPT_BY_ID](#r2_npc_bot_script_by_id) NPC Bot Script By ID (ai)
- [R2_NPC_GROUP_SCRIPT_BY_NAME](#r2_npc_group_script_by_name) NPC Group Script By Name (ai)
- [OUTPOST_CREATE_SQUAD](#outpost_create_squad) Outpost Create Squad (ai)
- [OUTPOST_SPAWN_SQUAD](#outpost_spawn_squad) Outpost Spawn Squad (ai)
- [OUTPOST_DESPAWN_SQUAD](#outpost_despawn_squad) Outpost Despawn Squad (ai)
- [OUTPOST_DELETE_SQUAD](#outpost_delete_squad) Outpost Delete Squad (ai)
- [OUTPOST_DESPAWN_ALL_SQUADS](#outpost_despawn_all_squads) Outpost Despawn All Squads (ai)
- [OUTPOST_OWNER](#outpost_owner) Outpost Set Owner (ai)
- [OUTPOST_ATTACKER](#outpost_attacker) Outpost Set Attacker (ai)
- [OUTPOST_STATE](#outpost_state) Outpost Set State (ai)
- [OUTPOST_EVENT](#outpost_event) Outpost Event (ai)
- [OUTPOST_SET_BUILDING_BOT_SHEET](#outpost_set_building_bot_sheet) Outpost Set Building Bot Sheet (ai)
- [EVENT_CREATE_NPC_GROUP](#event_create_npc_group) Event Create NPC Group (ai)
- [EVENT_NPC_GROUP_SCRIPT](#event_npc_group_script) Event NPC Group Script (ai)
- [EVENT_FAUNA_BOT_SET_RADII](#event_fauna_bot_set_radii) Event Fauna Bot Set Radii (ai)
- [EVENT_FAUNA_BOT_RESET_RADII](#event_fauna_bot_reset_radii) Event Fauna Bot Reset Radii (ai)
- [EVENT_BOT_CAN_AGGRO](#event_bot_can_aggro) Event Bot Can Aggro (ai)
- [EVENT_BOT_SHEET](#event_bot_sheet) Event Bot Sheet (ai)
- [ASK_BOT_DESPAWN_NOTIFICATION](#ask_bot_despawn_notification) Ask Bot Despawn Notification (ai)
- [SPAWN_EASTER_EGG](#spawn_easter_egg) Spawn Easter Egg (ai)
- [DESPAWN_EASTER_EGG](#despawn_easter_egg) Despawn Easter Egg (ai)


# Snowball Client Events

- [ADD_ENTITY](#add_entity) Add Entity
- [REMOVE_ENTITY](#remove_entity) Remove Entity
- [ENTITY_POS](#entity_pos) Entity Position
- [ENTITY_TP](#entity_tp) Entity Teleport
- [HIT](#hit) Hit Entity
- [SNOWBALL](#snowball) Snowball Throw
- [IDENTIFICATION](#identification) Identification
- [CLS_UPDATE](#cls_update) Client Positoin Update
- [CLS_POSITION](#cls_position) Client Position


## VLP

Sent by: client, login
Received by: client, login

```cpp
struct VLPRequest {
    std::string username; // The username of the player
    std::string password; // The password for the player
    std::string application; // The application name (e.g., "Snowball")
};

struct VLPResponse {
    std::string reason; // The reason for the response, if empty success
};
```

## CS

Sent by: login, welcome
Received by: login, welcome

```cpp
struct CSRequest {
    int32_t shardID; // The shard the player wants to connect to
};

struct CSResponse {
    std::string cookie; // A cookie for the session
    std::string shardName; // The name of the shard
    std::string userPrivilege; // The user's privilege level
    std::string userExtendedPrivilege; // Extended privileges for the user
    uint32_t insdanceID; // The instance ID for the session
    uint32_t characterSlot; // The character slot the player is using
    std::string cookie; // A cookie for the session
};

```

## SCS

Sent by: login, welcome
Reveived by: client, login, welcome

```cpp
struct SCSResponse {
    std::string reason; // The reason for the failure
    std::string cookie; // optional, cookie for the session
};
```


## DC

Sent by: login, welcome
Received by: login, welcome

```cpp
```
