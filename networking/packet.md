---
layout: default
title: Packet Types
---

# Login Events

- [VLP](#vlp) Verify Login Password
- [SCS](#scs) Shard Choose Shard
- [DC](#dc) Disconnect

# Snowball Client Events

- [ADD_ENTITY](#add_entity) Add Entity
- [REMOVE_ENTITY](#remove_entity) Remove Entity
- [ENTITY_POS](#entity_pos) Entity Position
- [ENTITY_TP](#entity_tp) Entity Teleport
- [HIT](#hit) Hit Entity
- [CHAT](#chat) Chat Message
- [SNOWBALL](#snowball) Snowball Throw
- [IDENTIFICATION](#identification) Identification

## VLP

The VLP packet is used to verify the login password during the authentication process. It is sent from the client to the server after the initial connection is established.

```cpp
struct VLP {
    std::string username; // The username of the player
    std::string password; // The password for the player
    std::string application; // The application name (e.g., "Snowball")
};
```

## SCS
The SCS packet is sent by the server to the client to choose a shard for the player to connect to. It contains information about available shards and their statuses.

## DC
The DC packet is sent by the server to the client to disconnect the player from the game.

## ADD_ENTITY
The ADD_ENTITY packet is sent by the server to the client to add a new entity (such as a player or NPC) to the game world. It includes details about the entity's type, position, and other attributes.

## REMOVE_ENTITY
The REMOVE_ENTITY packet is sent by the server to the client to remove an entity from the game world. This can occur when a player logs out or an NPC is no longer relevant.

## ENTITY_POS
The ENTITY_POS packet is sent by the server to the client to update the position of an entity in the game world. This is crucial for maintaining accurate positioning and movement of entities.

## ENTITY_TP
The ENTITY_TP packet is sent by the server to the client to teleport an entity to a new position in the game world. This can be used for various purposes, such as moving players or NPCs to specific locations.

## HIT
The HIT packet is sent by the client to the server when a player hits an entity, such as another player or an NPC. It includes information about the entity being hit and the damage dealt.

## CHAT
The CHAT packet is sent by the client to the server to send a chat message. It includes the message content and the sender's information, allowing players to communicate with each other.

## SNOWBALL
The SNOWBALL packet is sent by the client to the server when a player throws a snowball. It includes details about the throw, such as the direction and force, allowing for accurate simulation of the snowball's trajectory.

## IDENTIFICATION
The IDENTIFICATION packet is sent by the client to the server to identify itself, typically during the login process. It includes information such as the player's username, version, and other relevant data to establish the player's identity in the game world.

