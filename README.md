# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_17:21:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,676 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 17:21:43 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:17:25 | Rathnapura (Kalu Ganga) | 1.62 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-12 17:16:10 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-12 17:14:28 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-12 17:11:17 | Giriulla (Maha Oya) | 1.73 | 🟢 Normal | -0.009 |  |
| 2026-12-12 17:10:56 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:10:43 | Ellagawa (Kalu Ganga) | 4.88 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-12 17:10:26 | Manampitiya (Mahaweli Ganga) | 3.11 | 🟡 Alert | -0.047 |  |
| 2026-12-12 17:09:08 | Glencourse (Kelani Ganga) | 9.75 | 🟢 Normal | -0.018 |  |
| 2026-12-12 17:08:08 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | -0.018 |  |
| 2026-12-12 17:08:04 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.046 |  |
| 2026-12-12 17:07:39 | Peradeniya (Mahaweli Ganga) | 3.41 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-12 17:05:31 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:05:23 | Moragaswewa (Deduru Oya) | 1.41 | 🟢 Normal | -0.023 |  |
| 2026-12-12 17:05:07 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:04:50 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:04:41 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:04:35 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-12 17:04:31 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:04:28 | Badalgama (Maha Oya) | 2.96 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:04:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.23 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:39 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | -0.031 |  |
| 2026-12-12 17:03:36 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | 0.246 | 🔺 Rising |
| 2026-12-12 17:03:36 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:29 | Thanamalwila (Kirindi Oya) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:22 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:18 | Hanwella (Kelani Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:04 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-12 17:02:57 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.049 |  |
| 2026-12-12 17:02:54 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-12 17:02:50 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:02:36 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 17:02:36 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 17:02:28 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:02:16 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 17:02:14 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.104 |  |
| 2026-12-12 17:01:34 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.780 | 🔺 Rising |
| 2026-12-12 17:01:32 | Thanthirimale (Malwathu Oya) | 6.07 | 🟡 Alert | -0.113 |  |
| 2026-12-12 17:00:50 | Siyambalanduwa (Heda Oya) | 1.80 | 🟢 Normal | -0.051 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 17:10:26 | Manampitiya (Mahaweli Ganga) | 3.11 | 🟡 Alert | -0.047 |  |
| 2026-12-12 17:01:32 | Thanthirimale (Malwathu Oya) | 6.07 | 🟡 Alert | -0.113 |  |
| 2026-12-12 17:01:34 | Padiyathalawa (Maduru Oya) | 2.00 | 🟢 Normal | 0.780 | 🔺 Rising |
| 2026-12-12 17:03:36 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | 0.246 | 🔺 Rising |
| 2026-12-12 17:17:25 | Rathnapura (Kalu Ganga) | 1.62 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-12 17:10:43 | Ellagawa (Kalu Ganga) | 4.88 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-12 17:16:10 | Magura (Kalu Ganga) | 1.48 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-12 17:02:54 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-12 17:14:28 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-12 17:04:35 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-12 17:07:39 | Peradeniya (Mahaweli Ganga) | 3.41 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-12 17:03:04 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-12 17:02:16 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 17:02:36 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 17:02:36 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 17:04:50 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:02:50 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:21:43 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:10:56 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:05:07 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:05:31 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:02:28 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 17:11:17 | Giriulla (Maha Oya) | 1.73 | 🟢 Normal | -0.009 |  |
| 2026-12-12 17:04:31 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:04:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.23 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:04:41 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:18 | Hanwella (Kelani Ganga) | 1.53 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:04:28 | Badalgama (Maha Oya) | 2.96 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:22 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:36 | Dunamale (Aththanagalu Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:03:29 | Thanamalwila (Kirindi Oya) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-12 17:08:08 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | -0.018 |  |
| 2026-12-12 17:09:08 | Glencourse (Kelani Ganga) | 9.75 | 🟢 Normal | -0.018 |  |
| 2026-12-12 17:05:23 | Moragaswewa (Deduru Oya) | 1.41 | 🟢 Normal | -0.023 |  |
| 2026-12-12 17:03:39 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | -0.031 |  |
| 2026-12-12 17:08:04 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.046 |  |
| 2026-12-12 17:02:57 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.049 |  |
| 2026-12-12 17:00:50 | Siyambalanduwa (Heda Oya) | 1.80 | 🟢 Normal | -0.051 |  |
| 2026-12-12 17:02:14 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -0.104 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)