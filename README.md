# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_10:29:50-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,745 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Padiyathalawa — Major Flood; 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 10:29:50 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.008 |  |
| 2026-12-09 10:16:53 | Thalgahagoda (Nilwala Ganga) | 1.65 | 🟡 Alert | 0.000 |  |
| 2026-12-09 10:12:09 | Moraketiya (Walawe Ganga) | 2.73 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:10:36 | Moragaswewa (Deduru Oya) | 7.98 | 🔴 Major Flood | 0.038 | 🔺 Rising |
| 2026-12-09 10:07:42 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:06:58 | Magura (Kalu Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-12-09 10:06:39 | Holombuwa (Kelani Ganga) | 1.57 | 🟢 Normal | -0.048 |  |
| 2026-12-09 10:06:06 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-09 10:06:01 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | -0.046 |  |
| 2026-12-09 10:05:59 | Horowpothana (Yan Oya) | 7.31 | 🟡 Alert | 0.032 | 🔺 Rising |
| 2026-12-09 10:05:34 | Thanamalwila (Kirindi Oya) | 1.80 | 🟢 Normal | -0.021 |  |
| 2026-12-09 10:05:26 | Badalgama (Maha Oya) | 4.60 | 🟢 Normal | -0.100 |  |
| 2026-12-09 10:05:14 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | -0.048 |  |
| 2026-12-09 10:05:11 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | -0.031 |  |
| 2026-12-09 10:04:37 | Thawalama (Gin Ganga) | 1.88 | 🟢 Normal | -0.025 |  |
| 2026-12-09 10:04:28 | Dunamale (Aththanagalu Oya) | 2.62 | 🟢 Normal | -0.046 |  |
| 2026-12-09 10:03:42 | Panadugama (Nilwala Ganga) | 4.67 | 🟢 Normal | -0.143 |  |
| 2026-12-09 10:03:34 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-09 10:03:21 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.020 |  |
| 2026-12-09 10:03:10 | Katharagama (Menik Ganga) | 1.46 | 🟢 Normal | -0.063 |  |
| 2026-12-09 10:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.45 | 🟢 Normal | -0.152 |  |
| 2026-12-09 10:02:48 | Padiyathalawa (Maduru Oya) | 6.85 | 🔴 Major Flood | 0.145 | 🔺 Rising |
| 2026-12-09 10:02:38 | Hanwella (Kelani Ganga) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-09 10:02:28 | Wellawaya (Kirindi Oya) | 1.47 | 🟢 Normal | -0.039 |  |
| 2026-12-09 10:02:19 | Giriulla (Maha Oya) | 3.79 | 🟢 Normal | -0.020 |  |
| 2026-12-09 10:02:18 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:02:15 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:02:07 | Rathnapura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.091 |  |
| 2026-12-09 10:02:04 | Nakkala (Kumbukkan Oya) | 3.07 | 🟢 Normal | -0.147 |  |
| 2026-12-09 10:01:59 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:01:52 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | -0.031 |  |
| 2026-12-09 10:01:38 | Weraganthota (Mahaweli Ganga) | 4.65 | 🟢 Normal | 0.361 | 🔺 Rising |
| 2026-12-09 10:01:35 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:01:28 | Manampitiya (Mahaweli Ganga) | 5.54 | 🟠 Minor Flood | 0.020 | 🔺 Rising |
| 2026-12-09 10:01:09 | Pitabeddara (Nilwala Ganga) | 1.53 | 🟢 Normal | -0.071 |  |
| 2026-12-09 10:00:54 | Galgamuwa (Mee Oya) | 5.80 | 🟡 Alert | -0.035 |  |
| 2026-12-09 10:00:46 | Thanthirimale (Malwathu Oya) | 4.98 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-09 10:00:18 | Siyambalanduwa (Heda Oya) | 2.58 | 🟢 Normal | 0.041 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 10:02:48 | Padiyathalawa (Maduru Oya) | 6.85 | 🔴 Major Flood | 0.145 | 🔺 Rising |
| 2026-12-09 10:10:36 | Moragaswewa (Deduru Oya) | 7.98 | 🔴 Major Flood | 0.038 | 🔺 Rising |
| 2026-12-09 10:01:28 | Manampitiya (Mahaweli Ganga) | 5.54 | 🟠 Minor Flood | 0.020 | 🔺 Rising |
| 2026-12-09 10:05:59 | Horowpothana (Yan Oya) | 7.31 | 🟡 Alert | 0.032 | 🔺 Rising |
| 2026-12-09 10:16:53 | Thalgahagoda (Nilwala Ganga) | 1.65 | 🟡 Alert | 0.000 |  |
| 2026-12-09 10:00:54 | Galgamuwa (Mee Oya) | 5.80 | 🟡 Alert | -0.035 |  |
| 2026-12-09 10:01:38 | Weraganthota (Mahaweli Ganga) | 4.65 | 🟢 Normal | 0.361 | 🔺 Rising |
| 2026-12-09 09:05:38 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-09 10:06:06 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-09 10:03:34 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-09 10:00:18 | Siyambalanduwa (Heda Oya) | 2.58 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-09 10:00:46 | Thanthirimale (Malwathu Oya) | 4.98 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-09 10:02:15 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:01:35 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:02:18 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:07:42 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:12:09 | Moraketiya (Walawe Ganga) | 2.73 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:01:59 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 10:29:50 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.008 |  |
| 2026-12-09 10:06:58 | Magura (Kalu Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-12-09 10:02:38 | Hanwella (Kelani Ganga) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-09 10:02:19 | Giriulla (Maha Oya) | 3.79 | 🟢 Normal | -0.020 |  |
| 2026-12-09 10:03:21 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | -0.020 |  |
| 2026-12-09 10:05:34 | Thanamalwila (Kirindi Oya) | 1.80 | 🟢 Normal | -0.021 |  |
| 2026-12-09 10:04:37 | Thawalama (Gin Ganga) | 1.88 | 🟢 Normal | -0.025 |  |
| 2026-12-09 10:05:11 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | -0.031 |  |
| 2026-12-09 10:01:52 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | -0.031 |  |
| 2026-12-09 10:02:28 | Wellawaya (Kirindi Oya) | 1.47 | 🟢 Normal | -0.039 |  |
| 2026-12-09 10:04:28 | Dunamale (Aththanagalu Oya) | 2.62 | 🟢 Normal | -0.046 |  |
| 2026-12-09 10:06:01 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | -0.046 |  |
| 2026-12-09 10:05:14 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | -0.048 |  |
| 2026-12-09 10:06:39 | Holombuwa (Kelani Ganga) | 1.57 | 🟢 Normal | -0.048 |  |
| 2026-12-09 10:03:10 | Katharagama (Menik Ganga) | 1.46 | 🟢 Normal | -0.063 |  |
| 2026-12-09 10:01:09 | Pitabeddara (Nilwala Ganga) | 1.53 | 🟢 Normal | -0.071 |  |
| 2026-12-09 10:02:07 | Rathnapura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.091 |  |
| 2026-12-09 10:05:26 | Badalgama (Maha Oya) | 4.60 | 🟢 Normal | -0.100 |  |
| 2026-12-09 10:03:42 | Panadugama (Nilwala Ganga) | 4.67 | 🟢 Normal | -0.143 |  |
| 2026-12-09 10:02:04 | Nakkala (Kumbukkan Oya) | 3.07 | 🟢 Normal | -0.147 |  |
| 2026-12-09 10:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.45 | 🟢 Normal | -0.152 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)