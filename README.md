# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_10:19:57-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,537 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 10:19:57 | Galgamuwa (Mee Oya) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:16:59 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | -0.008 |  |
| 2026-12-30 10:11:49 | Thanthirimale (Malwathu Oya) | 1.65 | 🟢 Normal | -0.019 |  |
| 2026-12-30 10:11:08 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:11:07 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:10:57 | Panadugama (Nilwala Ganga) | 3.35 | 🟢 Normal | -0.027 |  |
| 2026-12-30 10:10:53 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:07:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:07:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.59 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-30 10:06:27 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 10:06:13 | Rathnapura (Kalu Ganga) | 2.58 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 10:05:41 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.086 |  |
| 2026-12-30 10:05:31 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.103 |  |
| 2026-12-30 10:05:23 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.233 |  |
| 2026-12-30 10:04:51 | Magura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.040 |  |
| 2026-12-30 10:04:49 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-30 10:04:38 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:04:18 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 10:04:12 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | -0.099 |  |
| 2026-12-30 10:04:08 | Thalgahagoda (Nilwala Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-30 10:03:42 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:03:38 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:03:31 | Hanwella (Kelani Ganga) | 2.08 | 🟢 Normal | -0.040 |  |
| 2026-12-30 10:03:21 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 10:03:13 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 10:02:59 | Baddegama (Gin Ganga) | 1.51 | 🟢 Normal | -0.022 |  |
| 2026-12-30 10:02:47 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.077 |  |
| 2026-12-30 10:02:43 | Horowpothana (Yan Oya) | 2.94 | 🟢 Normal | 0.199 | 🔺 Rising |
| 2026-12-30 10:02:36 | Siyambalanduwa (Heda Oya) | 2.26 | 🟢 Normal | -0.110 |  |
| 2026-12-30 10:02:24 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-30 10:02:22 | Wellawaya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.080 |  |
| 2026-12-30 10:02:13 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | 0.274 | 🔺 Rising |
| 2026-12-30 10:01:44 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:01:26 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:01:21 | Kuda Oya (Kirindi Oya) | 2.28 | 🟢 Normal | -0.171 |  |
| 2026-12-30 10:01:17 | Thanamalwila (Kirindi Oya) | 2.55 | 🟢 Normal | -0.251 |  |
| 2026-12-30 10:01:12 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-30 10:01:06 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | -0.056 |  |
| 2026-12-30 10:00:57 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:00:40 | Nakkala (Kumbukkan Oya) | 2.18 | 🟢 Normal | -0.061 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 10:02:13 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | 0.274 | 🔺 Rising |
| 2026-12-30 10:03:13 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 10:02:43 | Horowpothana (Yan Oya) | 2.94 | 🟢 Normal | 0.199 | 🔺 Rising |
| 2026-12-30 10:01:12 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-30 10:07:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.59 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-30 10:04:49 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-30 10:06:27 | Badalgama (Maha Oya) | 2.23 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 10:06:13 | Rathnapura (Kalu Ganga) | 2.58 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 10:03:21 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 10:04:18 | Ellagawa (Kalu Ganga) | 5.04 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 10:00:57 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:10:53 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:04:38 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:19:57 | Galgamuwa (Mee Oya) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:11:08 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:07:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:01:44 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:01:26 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:03:42 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:05:43 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:16:59 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | -0.008 |  |
| 2026-12-30 10:04:08 | Thalgahagoda (Nilwala Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-30 10:11:49 | Thanthirimale (Malwathu Oya) | 1.65 | 🟢 Normal | -0.019 |  |
| 2026-12-30 10:02:24 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-30 10:02:59 | Baddegama (Gin Ganga) | 1.51 | 🟢 Normal | -0.022 |  |
| 2026-12-30 10:10:57 | Panadugama (Nilwala Ganga) | 3.35 | 🟢 Normal | -0.027 |  |
| 2026-12-30 10:03:31 | Hanwella (Kelani Ganga) | 2.08 | 🟢 Normal | -0.040 |  |
| 2026-12-30 10:04:51 | Magura (Kalu Ganga) | 1.72 | 🟢 Normal | -0.040 |  |
| 2026-12-30 10:01:06 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | -0.056 |  |
| 2026-12-30 10:00:40 | Nakkala (Kumbukkan Oya) | 2.18 | 🟢 Normal | -0.061 |  |
| 2026-12-30 10:02:47 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.077 |  |
| 2026-12-30 10:02:22 | Wellawaya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.080 |  |
| 2026-12-30 10:05:41 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.086 |  |
| 2026-12-30 10:04:12 | Giriulla (Maha Oya) | 2.13 | 🟢 Normal | -0.099 |  |
| 2026-12-30 10:05:31 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | -0.103 |  |
| 2026-12-30 10:02:36 | Siyambalanduwa (Heda Oya) | 2.26 | 🟢 Normal | -0.110 |  |
| 2026-12-30 10:01:21 | Kuda Oya (Kirindi Oya) | 2.28 | 🟢 Normal | -0.171 |  |
| 2026-12-30 10:05:23 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.233 |  |
| 2026-12-30 10:01:17 | Thanamalwila (Kirindi Oya) | 2.55 | 🟢 Normal | -0.251 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)