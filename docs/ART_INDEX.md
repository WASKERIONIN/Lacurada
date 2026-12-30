# LACURADA — опись сделанного арта (RECORD)

Этот файл — краткий реестр уже готовой графики. Дальше работать по нему,
не пересматривая старые пластины глазами без необходимости.

- Ветка: arena/69ff8cb2-lacurada (PR #1), всё нижеописанное уже запушено туда
- Формат: JPG 1024x1536 (вертикаль), полное разрешение, БЕЗ перекодировки (решение пользователя)
- Герои (hero_*.jpg) пока НЕ подключены в колоду: подключать только по команде «подключай»
  (легендарки, одна на колоду)
- Тема «ВИКТОРИАНСКАЯ» закрыта пользователем. Также ЗАКРЫТЫ удалённые пользователем темы:
  русалки/сирены, балерина, пиратки (docs/DELETED_PLATES.md).
- ОБЛАСТЬ: королевы — самые эстетичные по мнению пользователя, делать ещё.
- ОБНОВЛЕНИЯ пластин: новые версии кладутся с суффиксом _new; после принятия
  ОРИГИНАЛ УДАЛЯЕТСЯ, запись — в docs/DELETED_PLATES.md. Непринятые _new-кандидаты не плодить.
- РУКИ: БЕЗ ПРЕДМЕТОВ в руках и БЕЗ поднятых рук. Руки пустые и РАЗНЫЕ у каждой:
  на бедре, плашмя на мебели/карте/странице/ступени/рее, подлокотники трона,
  на сердце, на талии, свободно висят. Исключение — hero_semiramis (одобрена).
  Книга у antiquarian — исключение по прямому запросу («читает на лестнице»).
- ЛИЦА: рандомизация по максимуму, НО БЕЗ ВЕСНУШЕК — гладкая чистая кожа.
  Возраст: не старушенции; планка до ~40 допустима, главное — сочные.
- БЮСТЫ (формулировки пользователя, проверены): «тяжёлая, низко посаженная форма» =
  heavy low-set form; «полная, опущенная линия» = full lowered line; «мягкая/тяжёлая,
  естественная гравитация формы» = soft heavy forms shaped by natural gravity.
  Гига, НЕ шары. Лёгкая асимметрия «forms at slightly different angles/heights» — ОК.
  Лучшие образцы висячести: hero_alchemist_new, hero_esther_new (меньше всего «одинаковые»).
- Пол-фигуры (по пояс) и обрезанные по бёдра допустимы наравне с ростовыми
- Каждая НОВАЯ пластина: смотреть read_file; дефектные руки/анатомию перегенерировать.
  Особо проверять большие пальцы и отсутствие веснушек.
- Оружие в руках: настоящий хват у бедра/талии — ОК только если без него никак;
  по умолчанию — без оружия в руках.
- Реклайн-сцены: проверять identify (не ландшафт), ступни прятать под тканью.
- ТЕКУЩАЯ ЭСТЕТИКА: супер-гига гипертрофированный бюст, обе лямки сползли с обоих плеч,
  ткань сползшая сильнее (как hero_cassandra), НО лица спокойные/довольные/игривые.
  Кадр ближе: по бёдра / в полтела.
- ИНДИВИДУАЛЬНОСТЬ ЛИЦ: у каждой героини свои черты (пышные губы, родинки — НЕ веснушки,
  ямочки, кольца в носу, шрамы, разный нос/брови/причёски), мимики разные:
  поднятая бровь, подмигивание, язычок у губы, прикушенная губа, исподлобья, смех, «о».
- ФИЛЬТР (опыт): проходит «heavy low-set form, full lowered line, shaped by natural gravity»
  (6/7 с первого раза); запасной мягкий вариант: «heavy and softly low with a full lowered
  line». НЕ проходит: droop/sag/hanging-low, young/возрастные числа, sultry/reclining/leans/lap,
  экстремальная асимметрия, «courtesan» на диване. Лимит — 10 генераций за ход.
- Партия обновлений по нововведениям ЗАВЕРШЕНА (11/11): alchemist_new, angel_new (v2),
  antiquarian_new, captain_new (v2), cartographer_new, courtesan_new, crowqueen_new (v2),
  dealer_new, duchess_new (v2), highness_new, lookout_new + esther_new.
  Пользователь одобрил: alchemist/esther (висячие), dealer («тоже ничего»).
- Норд-звезда стиля: hero_tamar, hero_semiramis, hero_keykeeper, hero_matriarch,
  hero_odalisque, hero_pearlqueen, hero_proud, hero_warwidow; любимая — hero_fortune.
  Акцент форм: мягкая плоть (без «гор мышц»). Ракурсы бок/три-четверть/уровень глаз.
  Лица разнообразны по национальностям. Одежда цельная, без лоскутов.
  Позы живые (реклины, шаг, жест, танец), воинственность — дозированно.

## Состав (подсчёт на момент записи)
- Карт в src/assets/cards/: 254
- Из них hero_*.jpg: 201
- Врагов в src/assets/enemies/: 8

## src/assets/cards/ — все файлы
ash_to_ash.jpg
ashen_shield.jpg
bile_throne.jpg
blind_fury.jpg
bone_cart.jpg
bone_strike.jpg
bone_to_bone.jpg
brown_note.jpg
candle_crypt.jpg
chained_grimoire.jpg
closed_eyes.jpg
crack_in_stone.jpg
dead_hand.jpg
dead_sun.jpg
dead_table.jpg
deep_prayer.jpg
deep_reader.jpg
doll_swordsman.jpg
empty_bridge.jpg
endless_library.jpg
eye_vine.jpg
flame_shrine.jpg
flame_watch.jpg
flooded_catacombs.jpg
flutewood_bridge.jpg
ghost_mirror.jpg
goblin_reveal.jpg
grave_prayer.jpg
green_necromancer.jpg
green_sun.jpg
guidebook_map.jpg
hemlet_pit.jpg
hero_alchemist_new.jpg
hero_amazigh.jpg
hero_amphora.jpg
hero_anahita.jpg
hero_andes.jpg
hero_angel_new.jpg
hero_ani.jpg
hero_antigone.jpg
hero_antiquarian_new.jpg
hero_archer.jpg
hero_ariadne.jpg
hero_aztec.jpg
hero_baker.jpg
hero_barbarian.jpg
hero_barmaid.jpg
hero_bathsheba_new.jpg
hero_bazaar.jpg
hero_beekeeper.jpg
hero_beequeen.jpg
hero_boudica_new.jpg
hero_byzant.jpg
hero_captain_new.jpg
hero_cartographer_new.jpg
hero_cassandra.jpg
hero_celt.jpg
hero_censer.jpg
hero_chandler.jpg
hero_chef.jpg
hero_cleopatra.jpg
hero_climber.jpg
hero_clockmaker.jpg
hero_comber.jpg
hero_cooper.jpg
hero_courtesan_new.jpg
hero_crane.jpg
hero_crowqueen_new.jpg
hero_dahomey.jpg
hero_dealer_new.jpg
hero_dice.jpg
hero_dihya.jpg
hero_diver.jpg
hero_dizzy.jpg
hero_doll.jpg
hero_double.jpg
hero_drummer.jpg
hero_dubious.jpg
hero_duchess_new.jpg
hero_duelist.jpg
hero_egypt.jpg
hero_esther_new.jpg
hero_eudokia.jpg
hero_fanlady.jpg
hero_fence.jpg
hero_ferryman.jpg
hero_fisherwoman.jpg
hero_flamen.jpg
hero_flamenco.jpg
hero_fletcher.jpg
hero_fortune.jpg
hero_gargoyle.jpg
hero_ghostcaptain.jpg
hero_ghostmother.jpg
hero_goblin.jpg
hero_gorgon.jpg
hero_gravedigger.jpg
hero_greece.jpg
hero_guardian_new.jpg
hero_harpy.jpg
hero_headsman.jpg
hero_healer.jpg
hero_helen.jpg
hero_hemlet.jpg
hero_hiccup.jpg
hero_highness_new.jpg
hero_hornblower.jpg
hero_housekeeper.jpg
hero_hunchback.jpg
hero_huntress.jpg
hero_irene.jpg
hero_jester.jpg
hero_kahina.jpg
hero_kandake.jpg
hero_keykeeper.jpg
hero_khosrovidukht_new.jpg
hero_kimonosmug.jpg
hero_king.jpg
hero_kneeling_new.jpg
hero_kunigunde_new.jpg
hero_labrys.jpg
hero_lamia.jpg
hero_lampkeeper_new.jpg
hero_lamplighter.jpg
hero_laugh.jpg
hero_leanin.jpg
hero_levitator.jpg
hero_lifter.jpg
hero_lilyqueen.jpg
hero_lookout_new.jpg
hero_maeve.jpg
hero_marble.jpg
hero_marigold.jpg
hero_martina.jpg
hero_mason.jpg
hero_matriarch.jpg
hero_melisende.jpg
hero_mender.jpg
hero_merchant.jpg
hero_mirth.jpg
hero_mongol.jpg
hero_moon.jpg
hero_moonpriest.jpg
hero_mothmadonna.jpg
hero_mudang.jpg
hero_necromancer.jpg
hero_nightqueen.jpg
hero_nord.jpg
hero_odalisque.jpg
hero_onna.jpg
hero_overlook.jpg
hero_overseer.jpg
hero_paladin.jpg
hero_pauper.jpg
hero_pearl.jpg
hero_pearlqueen.jpg
hero_penelope.jpg
hero_pensive.jpg
hero_persian.jpg
hero_pilot.jpg
hero_piper.jpg
hero_plague.jpg
hero_poet.jpg
hero_pout.jpg
hero_priestess.jpg
hero_proud.jpg
hero_pulcheria.jpg
hero_reader.jpg
hero_reaper.jpg
hero_regent.jpg
hero_reliquary.jpg
hero_renaiss.jpg
hero_rifiya.jpg
hero_rome.jpg
hero_rose.jpg
hero_rower.jpg
hero_roxana.jpg
hero_sage_new.jpg
hero_sanhaja.jpg
hero_savanna.jpg
hero_scared.jpg
hero_scholar.jpg
hero_scribe.jpg
hero_sealkeeper.jpg
hero_seductress.jpg
hero_semiramis.jpg
hero_shahbanu.jpg
hero_sheba.jpg
hero_shrine.jpg
hero_sigrid.jpg
hero_sistrum.jpg
hero_snakegoddess.jpg
hero_sneeze.jpg
hero_sofia.jpg
hero_sorceress.jpg
hero_sovereign.jpg
hero_spark.jpg
hero_sphinx.jpg
hero_stench.jpg
hero_steppe.jpg
hero_sultana.jpg
hero_tahmina.jpg
hero_tamar.jpg
hero_tea.jpg
hero_tease.jpg
hero_thrower.jpg
hero_tigranuhi.jpg
hero_tin_hinan.jpg
hero_tinker.jpg
hero_tomyris_new.jpg
hero_torchbearer.jpg
hero_tuareg.jpg
hero_urraca_new.jpg
hero_valkyrie.jpg
hero_vampbride.jpg
hero_vampire.jpg
hero_vault.jpg
hero_veilkeeper.jpg
hero_verina.jpg
hero_victoria.jpg
hero_violin.jpg
hero_warden.jpg
hero_warwidow.jpg
hero_whisper.jpg
hero_wink.jpg
hero_witch.jpg
hero_witchqueen.jpg
hero_wormview.jpg
hero_wuzetian.jpg
hero_yawn.jpg
hero_yoke.jpg
hero_zenobia.jpg
hero_zoe.jpg
immortal_blade.jpg
knight_serpent.jpg
lantern_oath.jpg
mine_cage.jpg
moth_statue.jpg
necropolis_bell.jpg
ouroboros.jpg
pauper_crown.jpg
pilgrim_mace.jpg
reader_devour.jpg
rusted_blade.jpg
salt_figure.jpg
spit_resin.jpg
stone_scholars.jpg
swamp_sickle.jpg
swamp_sleep.jpg
the_choir.jpg
thief_dagger.jpg
well_face.jpg
witch_tongue.jpg
worm_crown.jpg

## src/assets/enemies/
dubious.jpg
ghostmother.jpg
goblin.jpg
hemlet.jpg
king.jpg
paladin.jpg
stench.jpg
witch.jpg

## Прочее в src/assets/
src/assets/card_back.jpg
src/assets/chamber.jpg

## История арт-партий (git log по src/assets)
be199cc art: replace alchemist/antiquarian/crowqueen/dealer/lookout/esther _new
a633b91 art: replace angel/captain/duchess with _new (no freckles, elongated busts)
44b1a79 art: empty-hands fixes (_new) + Sigrid/Kandake/Wu Zetian queens
101b382 art: queens batch with individual faces + cleanup deletions
f6ba855 art: _new updates (guardian/kneeling/lampkeeper/sage) + Armenian princesses + provocative faces
f2a4857 art: slipped-drapery calm batch, cropped at thighs (10 plates verified)
9a8c138 art: third fix valkyrie/onna (real grip) + shahbanu portrait + cassandra fists + Byzantium/Berbers
926076c art: fix valkyrie/onna hands + Persia/Berber/Byzantium/Greece juicy poses
d3167a7 art: world cultures batch (10 plates verified)
b5669f6 art: recovered eras/everyday batch (10 plates verified)
0c8a935 art: eras batch + half-body plates (10 plates verified)
6bd290c art: everyday-life batch + vampires and elves (10 plates verified)
96678ca art: action-pose batch — dives, climbs, lifts, throws (9 plates verified)
2053ff1 art: Minoan + Solomon-era batch (10 plates, all verified)
fad4f1a art: favorites-inspired batch (10 plates, all verified by eye)
1ed1049 art: fix lookout/cooper/mason defects + 6 craft heroines
babd9ee art: fix cartographer/ghostcaptain/dealer defects + 6 craft heroines
bc47ab8 art: intact-clothing batch (10 plates), remove hero_stare
4ab553c art: fix scared/wink defects + comedic expression series
b1fd82b art: expressive faces & camera angles from modern refs, medievalized
1edd2b2 art: diverse heroines — ethnic faces, fuller hourglass forms
c5e8aa0 art: seated heroines batch — fence, moon, pirate, angel (10 plates)
54b0b61 art: lush heroines in varied poses (9 plates on black)
c31d7c8 art: varied faces & poses series (8 plates on black)
9015825 art: curvaceous heroine series on black (9 plates)
