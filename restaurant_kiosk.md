# **SER Bojangles AI Ordering Kiosk**

This design treats the kiosk as an interactive, animated restaurant experience rather than a conventional touchscreen menu. A virtual Bojangles host welcomes customers, talks naturally, presents food visually, takes orders, answers questions, and can optionally use weather and calendar information to make relevant suggestions.

The important SER feature is that **the AI controls the experience through bytecode instructions**, while the local SER Runtime handles the graphics, character animation, audio, menu assets, order processing, and device input.

The following is an illustrative prototype, not an official Bojangles ordering system or a representation of its current prices and menu configuration.

# SER EXPERIENCE PROJECT

## BOJANGLES — AI DRIVE-THROUGH & COUNTER KIOSK

**Experience ID:** `0xB001`\
**Application:** SER Experience Player\
**Experience Type:** Interactive Restaurant Ordering\
**Character:** Animated Bojangles Host\
**Display:** 3D character / animated food presentation / touch interface\
**Input:** Voice, touchscreen, optional keyboard\
**Output:** Graphics, speech, music, order display, receipt\
**External services:** Menu, inventory, POS, weather, calendar, customer preferences

---

# 1. EXPERIENCE OVERVIEW

The customer approaches the kiosk.

A friendly animated restaurant host appears on screen. The character has a complete 3D model, facial expressions, skeletal animation, voice, and gestures.

The character greets the customer and begins an interactive conversation.

The AI can:

- Welcome customers and explain the menu.
- Display food using animated 3D models and photographs.
- Recommend biscuits, chicken meals, sides, and drinks.
- Ask about portion sizes, sides, drinks, and modifications.
- Answer questions about ingredients and available allergen information from approved restaurant data.
- Check current menu availability.
- Build and modify an order.
- Show an itemized order total using live POS pricing.
- Confirm the order before submitting it.
- Send the completed order to the restaurant's POS system.
- Offer optional suggestions based on weather or calendar information.
- Present promotional graphics, animations, and audio.
- Switch between conversational and touchscreen ordering.

The AI is the conversational director. SER is the experience execution system.

---

# 2. CHARACTER DESIGN

## Character: BO

A friendly Southern restaurant host.

**Appearance**

- 3D animated character.
- Restaurant uniform and name badge.
- Friendly facial expression.
- Natural eye movement.
- Facial rig with lip synchronization.
- Skeletal body animation.
- Hand and arm gesture library.
- Idle animation and conversational listening animation.

**Character performance states**

| State ID | State      | Acting behavior               |
| -------- | ---------- | ----------------------------- |
| 00       | IDLE       | Standing naturally, breathing |
| 01       | GREETING   | Smiles, raises one hand       |
| 02       | LISTENING  | Looks toward customer         |
| 03       | SPEAKING   | Lip synchronization           |
| 04       | PRESENTING | Gestures toward menu          |
| 05       | THINKING   | Brief glance upward           |
| 06       | EXCITED    | Animated enthusiasm           |
| 07       | APOLOGETIC | Soft expression               |
| 08       | CONFIRMING | Nods and points toward order  |
| 09       | GOODBYE    | Waves farewell                |

**Facial expression dictionary**

| ID | Expression  |
| -- | ----------- |
| 00 | Neutral     |
| 01 | Smile       |
| 02 | Broad smile |
| 03 | Curious     |
| 04 | Thinking    |
| 05 | Surprised   |
| 06 | Concerned   |
| 07 | Reassuring  |
| 08 | Excited     |

---

# 3. ASSET MANIFEST

The SER Resource Manager loads assets progressively. The character can begin speaking before all high-resolution food models have finished downloading.

## Character assets

| Asset ID | Filename           | Type      | Purpose             |
| -------- | ------------------ | --------- | ------------------- |
| 1000     | `bo_host.glb`      | MODEL     | Main character      |
| 1001     | `bo_skeleton.bin`  | RIG       | Skeleton and joints |
| 1002     | `bo_face.bin`      | RIG       | Facial animation    |
| 1003     | `bo_idle.anim`     | ANIMATION | Idle movement       |
| 1004     | `bo_greeting.anim` | ANIMATION | Greeting            |
| 1005     | `bo_present.anim`  | ANIMATION | Menu presentation   |
| 1006     | `bo_listen.anim`   | ANIMATION | Listening           |
| 1007     | `bo_point.anim`    | ANIMATION | Pointing            |
| 1008     | `bo_wave.anim`     | ANIMATION | Farewell            |
| 1009     | `bo_voice.bank`    | AUDIO     | Character voice     |

## Food assets

| Asset ID | Filename               | Type     | Purpose               |
| -------- | ---------------------- | -------- | --------------------- |
| 1100     | `chicken_biscuit.glb`  | MODEL    | Chicken biscuit       |
| 1101     | `steak_biscuit.glb`    | MODEL    | Breaded steak biscuit |
| 1102     | `sausage_biscuit.glb`  | MODEL    | Sausage biscuit       |
| 1103     | `bo_berry.glb`         | MODEL    | Bo-Berry Biscuit      |
| 1104     | `chicken_meal.glb`     | MODEL    | Chicken meal          |
| 1105     | `seasoned_fries.glb`   | MODEL    | Fries                 |
| 1106     | `mac_cheese.glb`       | MODEL    | Macaroni and cheese   |
| 1107     | `sweet_tea.glb`        | MODEL    | Sweet tea             |
| 1108     | `biscuit_texture.ktx2` | TEXTURE  | Biscuit material      |
| 1109     | `chicken_texture.ktx2` | TEXTURE  | Chicken material      |
| 1110     | `food_lighting.bin`    | MATERIAL | Food display lighting |

## Interface assets

| Asset ID | Filename               | Type        |
| -------- | ---------------------- | ----------- |
| 1200     | `menu_background.ktx2` | TEXTURE     |
| 1201     | `bojangles_logo.png`   | IMAGE       |
| 1202     | `order_panel.ui`       | UI          |
| 1203     | `menu_icons.atlas`     | IMAGE ATLAS |
| 1204     | `weather_panel.ui`     | UI          |
| 1205     | `calendar_panel.ui`    | UI          |
| 1206     | `checkout_panel.ui`    | UI          |
| 1207     | `receipt_template.ui`  | UI          |

## Audio assets

| Asset ID | Filename                  | Purpose             |
| -------- | ------------------------- | ------------------- |
| 1300     | `restaurant_ambience.ogg` | Background ambience |
| 1301     | `southern_theme.ogg`      | Background music    |
| 1302     | `menu_select.wav`         | Menu selection      |
| 1303     | `order_confirm.wav`       | Confirmation        |
| 1304     | `order_complete.wav`      | Completed order     |
| 1305     | `welcome.wav`             | Greeting sound      |
| 1306     | `soft_transition.wav`     | Scene transition    |

---

# 4. SER EXPERIENCE FLOW

```
       CUSTOMER APPROACHES
               |
               v
        CHARACTER GREETING
               |
               v
        AI CONVERSATION
               |
               v
        CUSTOMER REQUEST
               |
               v
       CONTEXTUAL SERVICES
        /       |       \
   WEATHER   CALENDAR   MENU
        \       |       /
               |
               v
       AI RECOMMENDATIONS
               |
               v
        FOOD PRESENTATION
               |
               v
          ORDER BUILDER
               |
               v
        CUSTOMER REVIEWS
               |
               v
        ORDER CONFIRMATION
               |
               v
          POS SUBMISSION
               |
               v
         ORDER ACCEPTED
               |
               v
         THANK YOU / EXIT
```

---

# 5. SAMPLE INTERACTION

## Opening

**BO** *(smiling, raising his hand)*

"Well, hey there! Welcome to Bojangles! What can I get started for you today?"

*The character makes eye contact with the customer. The menu background fades in. A biscuit model appears on the display.*

**BO**

"Are you in the mood for a good biscuit, some chicken, or maybe a whole meal?"

**CUSTOMER**

"I think I'll have a steak biscuit."

**BO** *(enthusiastically gesturing toward the food display)*

"Now that's a good choice! Let me show you what we've got."

*A 3D breaded steak biscuit rotates slowly. The camera moves closer to show the biscuit and breaded steak.*

**BO**

"Would you like anything to drink with that?"

**CUSTOMER**

"Sweet tea."

**BO**

"Absolutely. Sweet tea coming right up. Would you like to see anything else?"

---

# 6. CONTEXTUAL AI SERVICES

The kiosk can use external services to make the interaction more useful. These services are optional and must be permission-controlled.

## Weather service

Example:

The customer says:

"It's cold outside today."

The AI obtains weather information for the restaurant's location, if the kiosk is configured to use it.

**BO**

"Sure is a chilly morning! Would you like to see some of our warm breakfast choices?"

The AI can then present breakfast items available from the live menu.

Weather does not change the menu or pricing. It only influences recommendations and presentation.

## Calendar service

Calendar integration is opt-in.

Example:

The customer has authorized a calendar connection and asks:

"Can you help me get something for my lunch meeting?"

The AI can ask:

"How many people are you ordering for?"

It may then use the authorized calendar information to help determine the customer's intended occasion or timing.

The kiosk should not display private calendar details to other customers or store them in the order record.

## Other contextual services

| Service    | Possible use                          |
| ---------- | ------------------------------------- |
| Weather    | Seasonal recommendations              |
| Calendar   | Optional meal planning                |
| Time       | Breakfast, lunch, dinner presentation |
| Inventory  | Available products                    |
| POS        | Current prices and order submission   |
| Loyalty    | Authorized rewards lookup             |
| Location   | Restaurant-specific menu              |
| Promotions | Active offers                         |
| Queue      | Order status and pickup estimates     |

The AI must never assume a product is available or a promotion applies without checking the restaurant's current systems.

---

# 7. SER OPCODE EXTENSIONS

The following opcode groups extend the earlier SER registry.

| Group ID | Name       | Responsibility                        |
| -------- | ---------- | ------------------------------------- |
| 10       | NARRATIVE  | Character dialogue and acting         |
| 11       | STREAM     | Streaming graphics, sound, and assets |
| 12       | RESTAURANT | Menu and order management             |
| 13       | CONTEXT    | Weather, calendar, and external data  |
| 14       | KIOSK      | Touch, voice, and display controls    |

Each instruction uses:

```
[GROUP][OPCODE][LENGTH_LO][LENGTH_HI][OPERANDS...]
```

All payload lengths are little-endian. Operands are decoded from the opcode schema.

## Group 10 — NARRATIVE

| Opcode | Name             | Operands                                      |
| ------ | ---------------- | --------------------------------------------- |
| 01     | NARRATIVE_BEGIN  | U16 experience, U16 scene                     |
| 02     | CAMERA           | U8 shot, U16 target, U16 duration             |
| 03     | ACTOR_STAGE      | U16 actor, U16 pose, U8 emotion, U8 intensity |
| 04     | DIALOGUE_REF     | U16 actor, U16 text, U8 delivery, U8 emotion  |
| 05     | ACTOR_ACTION     | U16 actor, U16 motion, U16 duration           |
| 06     | PAUSE            | U16 duration                                  |
| 07     | SOUND_EFFECT     | U16 asset, U8 gain                            |
| 08     | MUSIC            | U16 asset, U8 mode                            |
| 09     | LIGHTING         | U16 preset, U8 intensity                      |
| 0A     | EXPRESSION       | U16 actor, U8 expression, U8 intensity        |
| 0B     | GESTURE          | U16 actor, U16 gesture                        |
| 0C     | SUBTITLE         | U16 text                                      |
| 0D     | NARRATIVE_BRANCH | U16 expression, S16 offset                    |
| 0E     | SCENE_TRANSITION | U16 scene, U16 duration                       |
| 7F     | NARRATIVE_END    | No operands                                   |

## Group 11 — STREAM

| Opcode | Name            | Operands                                                   |
| ------ | --------------- | ---------------------------------------------------------- |
| 01     | STREAM_ASSET    | U16 asset, U8 type, U8 priority, U16 chunk size, U16 flags |
| 02     | STREAM_PLAY     | U16 asset, U8 channel, U16 fade                            |
| 03     | STREAM_STOP     | U16 asset, U16 fade                                        |
| 04     | STREAM_TEXTURE  | U16 asset, U16 target                                      |
| 05     | STREAM_MODEL    | U16 asset, U16 target                                      |
| 06     | STREAM_AUDIO    | U16 asset, U8 channel                                      |
| 07     | STREAM_MUSIC    | U16 asset, U8 mode                                         |
| 08     | STREAM_WAIT     | U16 asset                                                  |
| 09     | STREAM_RELEASE  | U16 asset                                                  |
| 0A     | STREAM_PRIORITY | U16 asset, U8 priority                                     |
| 0B     | STREAM_PROGRESS | U16 asset, U16 destination                                 |
| 0C     | STREAM_CANCEL   | U16 asset                                                  |
| 0D     | STREAM_FADE     | U16 asset, U16 duration                                    |
| 0E     | STREAM_COMMIT   | U16 asset                                                  |
| 7F     | STREAM_END      | No operands                                                |

## Group 12 — RESTAURANT

| Opcode | Name           | Operands                        |
| ------ | -------------- | ------------------------------- |
| 01     | MENU_LOAD      | U16 menu ID                     |
| 02     | MENU_QUERY     | U16 query ID                    |
| 03     | MENU_DISPLAY   | U16 product ID                  |
| 04     | MENU_CATEGORY  | U16 category ID                 |
| 05     | MENU_FILTER    | U16 filter ID                   |
| 06     | ORDER_BEGIN    | U16 order ID                    |
| 07     | ORDER_ADD      | U16 product ID, U16 quantity    |
| 08     | ORDER_MODIFIER | U16 product ID, U16 modifier ID |
| 09     | ORDER_REMOVE   | U16 product ID                  |
| 0A     | ORDER_TOTAL    | U16 destination                 |
| 0B     | ORDER_REVIEW   | U16 order ID                    |
| 0C     | ORDER_CONFIRM  | U16 order ID                    |
| 0D     | ORDER_SUBMIT   | U16 order ID                    |
| 0E     | ORDER_STATUS   | U16 order ID, U16 destination   |
| 0F     | ORDER_CANCEL   | U16 order ID                    |

## Group 13 — CONTEXT

| Opcode | Name               | Operands                         |
| ------ | ------------------ | -------------------------------- |
| 01     | WEATHER_REQUEST    | U16 location ID                  |
| 02     | WEATHER_RESULT     | U16 destination                  |
| 03     | CALENDAR_CONNECT   | U16 permission profile           |
| 04     | CALENDAR_QUERY     | U16 query ID                     |
| 05     | CALENDAR_RESULT    | U16 destination                  |
| 06     | TIME_QUERY         | U16 destination                  |
| 07     | PROMOTION_QUERY    | U16 destination                  |
| 08     | INVENTORY_QUERY    | U16 product ID, U16 destination  |
| 09     | CONTEXT_BIND       | U16 context ID, U16 destination  |
| 0A     | CONTEXT_RELEASE    | U16 context ID                   |
| 0B     | CONTEXT_PERMISSION | U16 context ID, U8 permission    |
| 0C     | CONTEXT_TIMEOUT    | U16 context ID, U16 milliseconds |

## Group 14 — KIOSK

| Opcode | Name          | Operands                    |
| ------ | ------------- | --------------------------- |
| 01     | TOUCH_ENABLE  | U8 enabled                  |
| 02     | VOICE_ENABLE  | U8 enabled                  |
| 03     | VOICE_CAPTURE | U16 destination             |
| 04     | VOICE_STOP    | No operands                 |
| 05     | UI_SHOW       | U16 panel ID                |
| 06     | UI_HIDE       | U16 panel ID                |
| 07     | UI_FOCUS      | U16 control ID              |
| 08     | UI_BIND       | U16 control ID, U16 data ID |
| 09     | UI_UPDATE     | U16 control ID, U16 data ID |
| 0A     | UI_TRANSITION | U16 panel ID, U16 duration  |
| 0B     | DISPLAY_SLEEP | No operands                 |
| 0C     | DISPLAY_WAKE  | No operands                 |
| 0D     | RECEIPT_PRINT | U16 order ID                |
| 0E     | SESSION_RESET | No operands                 |

---

# 8. ASSET STREAMING DESIGN

The kiosk should not wait for every asset before it can begin.

The player uses prioritized asset streaming.

| Priority | Resource                                 | Loading policy |
| -------- | ---------------------------------------- | -------------- |
| 0        | Character voice and low-resolution model | Immediate      |
| 1        | Menu UI and essential graphics           | Immediate      |
| 2        | Popular food images and models           | Background     |
| 3        | High-resolution food textures            | On demand      |
| 4        | Promotional animations                   | Background     |
| 5        | Optional music and additional scenes     | Background     |

The character can begin greeting the customer while the food models are still loading.

The Resource Manager caches downloaded assets locally and verifies their package identity and integrity before use.

A failed optional asset must not prevent ordering. The player should fall back to a static menu image or text.

---

# 9. ORDER SAFETY AND TRANSACTION RULES

The AI can build an order, but it cannot silently finalize one.

The transaction sequence is:

1. Retrieve the active restaurant menu.
2. Check availability.
3. Build the order.
4. Obtain current prices from the POS.
5. Display itemized quantities and modifications.
6. Display the total and applicable charges.
7. Ask the customer to confirm.
8. Submit through the authorized POS adapter.
9. Wait for acceptance.
10. Display the order number or an error.

The AI must not invent menu items, prices, ingredients, allergen information, or availability.

Calendar and weather services are independent of the order transaction. Their data must not automatically modify an order.



## **8. Columnar SER assembly and hexadecimal stream**

Here is the actual illustrative instruction stream for the opening kiosk experience. Each row contains a complete instruction, its offset, its hexadecimal bytes, its decoded assembly, and what the customer sees.

The encoding is:

`[GROUP] [OPCODE] [PAYLOAD LENGTH LOW] [PAYLOAD LENGTH HIGH] [PAYLOAD]`

All multibyte integers in the payload are little-endian.

# BOJANGLES KIOSK — SER BYTECODE LISTING

## Segment A — Load experience and initialize the character

| Offset | Hex bytes                             | SER assembly                                    | Runtime / acting commentary          |
| ------ | ------------------------------------- | ----------------------------------------------- | ------------------------------------ |
| 0000   | `10 01 04 00 01 B0 01 00`             | NARRATIVE_BEGIN 0xB001, scene 1                 | Begin Bojangles kiosk experience.    |
| 0008   | `11 01 08 00 E8 03 01 00 00 08 01 00` | STREAM_ASSET 1000, MODEL, P0, 2048, flags 1     | Stream character model.              |
| 0014   | `11 01 08 00 E9 03 02 01 00 04 01 00` | STREAM_ASSET 1001, RIG, P1, 1024, flags 1       | Load skeleton and rig.               |
| 0020   | `11 01 08 00 EB 03 03 01 00 08 00 00` | STREAM_ASSET 1003, ANIMATION, P1, 2048, flags 0 | Load idle animation.                 |
| 002C   | `11 01 08 00 F4 03 04 02 00 08 01 00` | STREAM_ASSET 1012, AUDIO, P2, 2048, flags 1     | Load voice bank.                     |
| 0038   | `10 03 06 00 01 00 01 00 01 50`       | ACTOR_STAGE 1, pose 1, emotion 1, intensity 80  | Character stands upright and smiles. |
| 0042   | `10 02 05 00 01 00 01 00 B8 0B`       | CAMERA 1, target 1, duration 3000               | Camera moves toward character.       |
| 004D   | `11 02 05 00 14 05 00 B8 0B`          | STREAM_PLAY 1300, channel 0, fade 3000          | Restaurant ambience fades in.        |
| 0058   | `10 08 03 00 15 05 01`                | MUSIC 1301, mode 1                              | Play background music.               |

## Segment B — Welcome and greeting

| Offset | Hex bytes                       | SER assembly                                  | Runtime / acting commentary              |
| ------ | ------------------------------- | --------------------------------------------- | ---------------------------------------- |
| 0061   | `10 05 06 00 01 00 E8 03 B0 04` | ACTOR_ACTION 1, motion 1000, 1200 ms          | Character raises hand in greeting.       |
| 006B   | `10 0A 04 00 01 00 01 5A`       | EXPRESSION 1, smile, intensity 90             | Broad friendly smile.                    |
| 0073   | `10 04 06 00 01 00 01 00 01 01` | DIALOGUE_REF 1, text 1, delivery 1, emotion 1 | "Well, hey there! Welcome to Bojangles!" |
| 007D   | `10 06 02 00 58 02`             | PAUSE 600 ms                                  | Allow greeting to finish.                |
| 0083   | `14 05 02 00 00 12`             | UI_SHOW 0x1200                                | Display main ordering panel.             |
| 0089   | `14 02 01 00 01`                | VOICE_ENABLE 1                                | Enable voice input.                      |
| 008E   | `14 01 01 00 01`                | TOUCH_ENABLE 1                                | Enable touchscreen.                      |

## Segment C — Menu presentation

| Offset | Hex bytes                             | SER assembly                                  | Runtime / acting commentary               |
| ------ | ------------------------------------- | --------------------------------------------- | ----------------------------------------- |
| 0093   | `11 01 08 00 4C 04 05 02 00 08 01 00` | STREAM_ASSET 1100, MODEL, P2, 2048, flags 1   | Load chicken biscuit model.               |
| 009F   | `11 01 08 00 4D 04 05 02 00 08 01 00` | STREAM_ASSET 1101, MODEL, P2, 2048, flags 1   | Load steak biscuit model.                 |
| 00AB   | `11 01 08 00 4E 04 05 02 00 08 01 00` | STREAM_ASSET 1102, MODEL, P2, 2048, flags 1   | Load sausage biscuit model.               |
| 00B7   | `11 01 08 00 B0 04 06 02 00 08 01 00` | STREAM_ASSET 1200, TEXTURE, P2, 2048, flags 1 | Load menu background.                     |
| 00C3   | `12 01 02 00 01 00`                   | MENU_LOAD 1                                   | Load active breakfast menu.               |
| 00C9   | `12 04 02 00 01 00`                   | MENU_CATEGORY 1                               | Select breakfast category.                |
| 00CF   | `10 05 06 00 01 00 ED 03 B0 04`       | ACTOR_ACTION 1, motion 1005, 1200 ms          | Character gestures toward menu.           |
| 00D9   | `10 04 06 00 01 00 02 00 02 01`       | DIALOGUE_REF 1, text 2, delivery 2, emotion 1 | "Are you in the mood for a good biscuit?" |

## Segment D — Customer asks for steak biscuit

| Offset | Hex bytes                       | SER assembly                                  | Runtime / acting commentary                  |
| ------ | ------------------------------- | --------------------------------------------- | -------------------------------------------- |
| 00E3   | `14 03 02 00 01 00`             | VOICE_CAPTURE 1                               | Capture customer's spoken request.           |
| 00E9   | `10 03 06 00 01 00 04 00 01 40` | ACTOR_STAGE 1, pose 4, thinking, intensity 64 | Character listens and considers the request. |
| 00F3   | `12 02 02 00 02 00`             | MENU_QUERY 2                                  | Query steak biscuit.                         |
| 00F9   | `12 03 02 00 01 04`             | MENU_DISPLAY 0x0401                           | Display selected menu product.               |
| 00FF   | `11 04 04 00 4D 04 01 04`       | STREAM_TEXTURE 1101, target 0x0401            | Attach food texture.                         |
| 0107   | `10 02 05 00 02 01 20 03`       | CAMERA 2, target 0x0102, 800 ms               | Move camera toward food.                     |
| 0110   | `10 04 06 00 01 00 03 00 01 01` | DIALOGUE_REF 1, text 3, delivery 1, emotion 1 | "Now that's a good choice!"                  |

## Segment E — Order construction

| Offset | Hex bytes                       | SER assembly                                  | Runtime / acting commentary         |
| ------ | ------------------------------- | --------------------------------------------- | ----------------------------------- |
| 011A   | `12 06 02 00 01 00`             | ORDER_BEGIN 1                                 | Create a new order.                 |
| 0120   | `12 07 04 00 01 04 01 00`       | ORDER_ADD 0x0401, quantity 1                  | Add steak biscuit.                  |
| 0128   | `12 0A 02 00 01 20`             | ORDER_TOTAL 0x2001                            | Calculate total using POS pricing.  |
| 012E   | `14 05 02 00 06 12`             | UI_SHOW 0x1206                                | Display order summary.              |
| 0134   | `10 05 06 00 01 00 F0 03 B0 04` | ACTOR_ACTION 1, motion 1008, 1200 ms          | Character nods.                     |
| 013E   | `10 04 06 00 01 00 04 00 01 01` | DIALOGUE_REF 1, text 4, delivery 1, emotion 1 | "Would you like anything to drink?" |

## Segment F — Contextual service demonstration

| Offset | Hex bytes                       | SER assembly                                  | Runtime / acting commentary                         |
| ------ | ------------------------------- | --------------------------------------------- | --------------------------------------------------- |
| 0148   | `13 06 02 00 01 20`             | TIME_QUERY 0x2001                             | Read local time.                                    |
| 014E   | `13 01 02 00 01 00`             | WEATHER_REQUEST 1                             | Request weather for configured restaurant location. |
| 0154   | `13 02 02 00 02 20`             | WEATHER_RESULT 0x2002                         | Store returned weather context.                     |
| 015A   | `13 07 02 00 03 20`             | PROMOTION_QUERY 0x2003                        | Check available promotions.                         |
| 0160   | `13 08 04 00 01 04 04 20`       | INVENTORY_QUERY 0x0401, destination 0x2004    | Verify steak biscuit availability.                  |
| 0168   | `10 04 06 00 01 00 05 00 03 03` | DIALOGUE_REF 1, text 5, delivery 3, emotion 3 | Present a contextual suggestion, if appropriate.    |

## Segment G — Confirmation and submission

| Offset | Hex bytes                       | SER assembly                                  | Runtime / acting commentary            |
| ------ | ------------------------------- | --------------------------------------------- | -------------------------------------- |
| 0172   | `12 0B 02 00 01 00`             | ORDER_REVIEW 1                                | Show full order.                       |
| 0178   | `10 04 06 00 01 00 06 00 01 01` | DIALOGUE_REF 1, text 6, delivery 1, emotion 1 | "Does everything look right?"          |
| 0182   | `14 03 02 00 02 00`             | VOICE_CAPTURE 2                               | Capture confirmation or correction.    |
| 0188   | `12 0C 02 00 01 00`             | ORDER_CONFIRM 1                               | Confirm order after customer approval. |
| 018E   | `12 0D 02 00 01 00`             | ORDER_SUBMIT 1                                | Send order through POS adapter.        |
| 0194   | `12 0E 04 00 01 00 05 20`       | ORDER_STATUS 1, destination 0x2005            | Check acceptance.                      |
| 019C   | `10 04 06 00 01 00 07 00 01 01` | DIALOGUE_REF 1, text 7, delivery 1, emotion 1 | "Thank you! We'll get that started."   |
| 01A6   | `14 0D 02 00 01 00`             | RECEIPT_PRINT 1                               | Print or display receipt.              |
| 01AC   | `10 7F 00 00`                   | NARRATIVE_END                                 | End this experience segment.           |



## **9. Character and food presentation**

[One  vibrant Disney Pixar - Free AI Image | Tensor.Art | Tensor.Art](https://images.openai.com/static-rsc-4/3SHBj4FunTmy-1DY1JO2fisxgfgQjyHtWxMbvRJu4tYc_nF8-Os1mb7ON6QB9QYUgoM8W5HmXrr9DL4DaXpv-G4IBnIpaIKcKZUWVj3lKceRcNDXAslEu0YGBRRzCt9wMF5hXS_7Mok4dsTaxQ7B30L-euMjwlMZnBXL8nWPi18?purpose=inline)

**BO — Kiosk host**

Animated Smart Object, facial rig, skeleton, voice and gesture library.

[Bojangles chicken biscuit Nutrition](https://images.openai.com/static-rsc-4/mUpKOE7TOTe_A7RD1q46_BA_s8onFK8FdrFcCOzS9iTyrqbd8DXVxb6dIdg9MyJfX6mnxxIMXFybOF-PMD3sCa_QI4drxJ412LvJVCm2d8b_Z79rOeNgNJBjA632RhBLpIWBdh3yzT7HuHi996BSgzkiAb4MmPkhM2NO4saw_aE?purpose=inline)

**Chicken biscuit**

Food model, high-resolution texture and menu presentation asset.

[Steak Biscuit | Tri-Arc Bojangles NC & VA](https://images.openai.com/static-rsc-4/VWPsVjvmFkK-pbfGn_nOW1bUXu4F6myWiXEsUdvThED2mILQBb5yf5Axr2EJz00r_Un3o9cr1V8Yty6lkprPUGmWyCqySJ2VyKAsOtCe10CoAhY-a-cDNwED6COP1tPdxcMX-k_Ww48wM2r04WoY9wcxo4bQp8t75CBq8ben_D4?purpose=inline)

**Steak biscuit**

Selectable food model with rotation and close-up camera sequence.

[Buy Now - Solo UltraClear TP12S 12 oz. Clear PET Plastic Squat Cold Cup | 1000 Units per Case | Dart | Eco-Friendly Disposable Packaging](https://images.openai.com/static-rsc-4/Y-U_AJYJO1QqFahFJ8tr8c5pdfbgroQE4iOeLt38jFLfB_XWeiZziwwuST8e5oYWB4Ejuyo11J15fHu0kMVOuQnkUNgEaB_vUl2RNxZvOZHU30tWEJvq-U_mH7UrUJUE8AUrT8JL1zPYEThDtloHv7yxVehEc01BCCw7zwDk7ZQ?purpose=inline)

**Sweet tea**

Drink asset with configurable size and live menu options.

## **10. Example customer-facing kiosk screen**

[What are Digital Menu Boards? Boost Restaurant Efficiency in India](https://images.openai.com/static-rsc-4/B_RoVSSB-gscuQR0XhjRcHNAWdntBDyiWoZhjokck2C2mtDA34oYPkDCZmMgjUYy26U-mFkyNKam1EUVO9FcTlV46lKLzEahBFYzk0agCL9vATcEgMUVWtarhwBdPrSGe_3U1o537-gI2kgEu5_HwT2Uts4hdA73TIM0H4ADvz8?purpose=inline)

[apac.scala.com](https://apac.scala.com/in/resources/blogs/the-ultimate-guide-to-digital-menu-boards-boosting-restaurant-efficiency-in-india/?utm_source=chatgpt.com)

The display is divided into three independently updated regions:

- **Character area:** BO talks, listens, gestures, and presents food.
- **Menu area:** Food images and 3D models stream in as needed.
- **Order area:** The live order, quantities, modifiers, prices, and confirmation.

The AI can update the menu area without restarting the character animation or rebuilding the entire screen.

## **11. How the AI controls the experience**

**AI Ordering Service**

Understands speech, chooses responses, accesses permitted context, and plans the next interaction.

**SER Experience Protocol**

Sends narrative events, menu requests, context requests, and bytecode segments.

**SER Runtime / VM**

Decodes instructions, manages assets, animates BO, updates the scene, plays audio, and controls the interface.

**Restaurant adapters**

POS, inventory, pricing, promotions and order status.

**Context adapters**

Weather, calendar, clock and authorized preferences.

**Customer Experience**

Character, graphics, voice, music, touchscreen and completed order.

## **12. Important runtime behavior**

A production kiosk needs some additional protections beyond the demonstration bytecode:

1. **POS authority:** Prices, availability, taxes, and final order acceptance must come from the restaurant's authorized systems.
2. **Order confirmation:** The AI must show the complete order and obtain customer approval before submission.
3. **Context privacy:** Calendar access must be explicitly authorized. Weather can use the restaurant location without needing personal calendar information.
4. **Streaming reliability:** If a 3D model or music file is unavailable, the kiosk must continue using a static image or text fallback.
5. **Audio isolation:** Customer speech capture should temporarily duck or pause background music.
6. **Session isolation:** Customer data, voice recordings, and order state must not leak into the next kiosk session.
7. **Network failure:** The kiosk should clearly indicate when POS submission has not succeeded. It must not report an order as accepted until the POS confirms it.
8. **Real-time performance:** Animation and audio continue locally while AI responses and assets arrive asynchronously.

**The key design advantage:** the AI does not need to transmit a new graphical interface every time the customer speaks. It sends a compact SER instruction sequence, and the kiosk uses its existing Smart Objects, animations, sound bank, menu assets, and renderer to produce the experience locally.

This gives you an AI-driven restaurant character that can talk, act, display food, stream new promotional content, react to weather or authorized calendar context, and construct a real order without turning the entire kiosk into a browser application.
