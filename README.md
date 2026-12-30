# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_08:03:50-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,444 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 08:03:50 | Thaldena (Mahaweli Ganga) | 1.61 | 🟢 Normal | -0.089 |  |
| 2026-12-30 08:03:48 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:03:44 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:03:29 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-30 08:03:11 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 08:03:06 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.060 |  |
| 2026-12-30 08:02:58 | Hanwella (Kelani Ganga) | 2.16 | 🟢 Normal | -0.031 |  |
| 2026-12-30 08:02:52 | Ellagawa (Kalu Ganga) | 5.02 | 🟢 Normal | -0.022 |  |
| 2026-12-30 08:02:48 | Rathnapura (Kalu Ganga) | 2.47 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-30 08:02:33 | Wellawaya (Kirindi Oya) | 1.81 | 🟢 Normal | -0.119 |  |
| 2026-12-30 08:02:24 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 08:01:50 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:01:50 | Dunamale (Aththanagalu Oya) | 1.69 | 🟢 Normal | -0.064 |  |
| 2026-12-30 08:01:20 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:01:19 | Thanthirimale (Malwathu Oya) | 1.65 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 08:01:15 | Kuda Oya (Kirindi Oya) | 2.70 | 🟢 Normal | -0.230 |  |
| 2026-12-30 08:01:12 | Manampitiya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.510 | 🔺 Rising |
| 2026-12-30 08:01:09 | Thanamalwila (Kirindi Oya) | 2.95 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-30 08:01:08 | Nawalapitiya (Mahaweli Ganga) | 1.32 | 🟢 Normal | -0.030 |  |
| 2026-12-30 08:01:06 | Moraketiya (Walawe Ganga) | 3.14 | 🟡 Alert | -0.042 |  |
| 2026-12-30 08:00:50 | Weraganthota (Mahaweli Ganga) | 0.46 | 🟢 Normal | -0.082 |  |
| 2026-12-30 08:00:32 | Nakkala (Kumbukkan Oya) | 2.30 | 🟢 Normal | -0.143 |  |
| 2026-12-30 08:00:18 | Horowpothana (Yan Oya) | 2.68 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-30 08:00:08 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.053 |  |
| 2026-12-30 07:25:37 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:24:30 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:23:36 | Thaldena (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.089 |  |
| 2026-12-30 07:21:26 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:18:32 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 08:01:06 | Moraketiya (Walawe Ganga) | 3.14 | 🟡 Alert | -0.042 |  |
| 2026-12-30 07:03:24 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | 0.550 | 🔺 Rising |
| 2026-12-30 08:01:12 | Manampitiya (Mahaweli Ganga) | 2.76 | 🟢 Normal | 0.510 | 🔺 Rising |
| 2026-12-30 07:09:57 | Peradeniya (Mahaweli Ganga) | 2.73 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-30 08:02:48 | Rathnapura (Kalu Ganga) | 2.47 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-30 08:01:09 | Thanamalwila (Kirindi Oya) | 2.95 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-30 08:00:18 | Horowpothana (Yan Oya) | 2.68 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-30 08:02:24 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 07:09:45 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-30 07:01:36 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 07:03:28 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 08:01:19 | Thanthirimale (Malwathu Oya) | 1.65 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 08:03:11 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 08:01:50 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:07:48 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:11:36 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:08:06 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:01:20 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:03:48 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:03:44 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:04:16 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:25:37 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:18:32 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-30 08:03:29 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-30 07:04:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | -0.010 |  |
| 2026-12-30 08:02:52 | Ellagawa (Kalu Ganga) | 5.02 | 🟢 Normal | -0.022 |  |
| 2026-12-30 08:01:08 | Nawalapitiya (Mahaweli Ganga) | 1.32 | 🟢 Normal | -0.030 |  |
| 2026-12-30 08:02:58 | Hanwella (Kelani Ganga) | 2.16 | 🟢 Normal | -0.031 |  |
| 2026-12-30 08:00:08 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.053 |  |
| 2026-12-30 08:03:06 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.060 |  |
| 2026-12-30 07:04:34 | Glencourse (Kelani Ganga) | 10.45 | 🟢 Normal | -0.060 |  |
| 2026-12-30 08:01:50 | Dunamale (Aththanagalu Oya) | 1.69 | 🟢 Normal | -0.064 |  |
| 2026-12-30 08:00:50 | Weraganthota (Mahaweli Ganga) | 0.46 | 🟢 Normal | -0.082 |  |
| 2026-12-30 08:03:50 | Thaldena (Mahaweli Ganga) | 1.61 | 🟢 Normal | -0.089 |  |
| 2026-12-30 07:02:23 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.113 |  |
| 2026-12-30 08:02:33 | Wellawaya (Kirindi Oya) | 1.81 | 🟢 Normal | -0.119 |  |
| 2026-12-30 08:00:32 | Nakkala (Kumbukkan Oya) | 2.30 | 🟢 Normal | -0.143 |  |
| 2026-12-30 08:01:15 | Kuda Oya (Kirindi Oya) | 2.70 | 🟢 Normal | -0.230 |  |
| 2026-12-30 07:07:09 | Siyambalanduwa (Heda Oya) | 2.62 | 🟢 Normal | -0.233 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)