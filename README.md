# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_01:31:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,796 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 01:31:16 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.061 |  |
| 2026-12-05 01:25:00 | Panadugama (Nilwala Ganga) | 5.26 | 🟡 Alert | 0.000 |  |
| 2026-12-05 01:14:58 | Ellagawa (Kalu Ganga) | 5.52 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-05 01:12:29 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-05 01:10:43 | Manampitiya (Mahaweli Ganga) | 2.23 | 🟢 Normal | -0.064 |  |
| 2026-12-05 01:09:28 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:09:07 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:08:19 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.023 |  |
| 2026-12-05 01:07:17 | Dunamale (Aththanagalu Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:06:15 | Putupaula (Kalu Ganga) | 1.35 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-05 01:06:00 | Baddegama (Gin Ganga) | 2.73 | 🟢 Normal | -0.052 |  |
| 2026-12-05 01:05:56 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:05:38 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:05:31 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | -0.009 |  |
| 2026-12-05 01:05:23 | Hanwella (Kelani Ganga) | 1.98 | 🟢 Normal | -0.011 |  |
| 2026-12-05 01:03:40 | Badalgama (Maha Oya) | 2.84 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:03:00 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:02:48 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:02:06 | Moragaswewa (Deduru Oya) | 2.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 01:01:57 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:01:49 | Thawalama (Gin Ganga) | 3.38 | 🟢 Normal | -0.030 |  |
| 2026-12-05 01:01:41 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | -0.082 |  |
| 2026-12-05 01:01:25 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | -0.022 |  |
| 2026-12-05 01:01:23 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:01:19 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:01:11 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:01:06 | Magura (Kalu Ganga) | 4.47 | 🟡 Alert | -0.032 |  |
| 2026-12-05 01:01:04 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.042 |  |
| 2026-12-05 01:00:26 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 00:10:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.12 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-05 01:25:00 | Panadugama (Nilwala Ganga) | 5.26 | 🟡 Alert | 0.000 |  |
| 2026-12-05 00:01:09 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-05 01:01:06 | Magura (Kalu Ganga) | 4.47 | 🟡 Alert | -0.032 |  |
| 2026-12-05 01:12:29 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.088 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 01:06:15 | Putupaula (Kalu Ganga) | 1.35 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-05 01:14:58 | Ellagawa (Kalu Ganga) | 5.52 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-05 01:02:06 | Moragaswewa (Deduru Oya) | 2.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 00:08:23 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 01:01:19 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:01:23 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:03:00 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:00:26 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:07:17 | Dunamale (Aththanagalu Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:05:38 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:03:26 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:01:11 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-05 01:05:31 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | -0.009 |  |
| 2026-12-05 01:09:07 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:09:28 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:03:40 | Badalgama (Maha Oya) | 2.84 | 🟢 Normal | -0.010 |  |
| 2026-12-05 00:03:22 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:05:56 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:01:57 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:02:48 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-05 01:05:23 | Hanwella (Kelani Ganga) | 1.98 | 🟢 Normal | -0.011 |  |
| 2026-12-05 01:01:25 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | -0.022 |  |
| 2026-12-05 01:08:19 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.023 |  |
| 2026-12-05 00:03:35 | Yaka Wewa (Ma Oya) | 0.80 | 🟢 Normal | -0.030 |  |
| 2026-12-05 01:01:49 | Thawalama (Gin Ganga) | 3.38 | 🟢 Normal | -0.030 |  |
| 2026-12-05 01:01:04 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.042 |  |
| 2026-12-05 00:01:05 | Horowpothana (Yan Oya) | 3.54 | 🟢 Normal | -0.050 |  |
| 2026-12-05 01:06:00 | Baddegama (Gin Ganga) | 2.73 | 🟢 Normal | -0.052 |  |
| 2026-12-05 01:31:16 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.061 |  |
| 2026-12-05 01:10:43 | Manampitiya (Mahaweli Ganga) | 2.23 | 🟢 Normal | -0.064 |  |
| 2026-12-05 01:01:41 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | -0.082 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)