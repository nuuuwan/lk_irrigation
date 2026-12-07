# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_18:22:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,261 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 18:22:28 | Horowpothana (Yan Oya) | 6.30 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 18:16:54 | Panadugama (Nilwala Ganga) | 5.72 | 🟡 Alert | -0.027 |  |
| 2026-12-07 18:09:28 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-07 18:09:26 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-07 18:08:40 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-07 18:07:58 | Manampitiya (Mahaweli Ganga) | 5.20 | 🟠 Minor Flood | 0.018 | 🔺 Rising |
| 2026-12-07 18:06:56 | Holombuwa (Kelani Ganga) | 2.50 | 🟢 Normal | -0.228 |  |
| 2026-12-07 18:06:28 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-07 18:05:47 | Glencourse (Kelani Ganga) | 11.45 | 🟢 Normal | 0.201 | 🔺 Rising |
| 2026-12-07 18:05:22 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-07 18:05:13 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.019 |  |
| 2026-12-07 18:04:55 | Badalgama (Maha Oya) | 3.85 | 🟢 Normal | 0.258 | 🔺 Rising |
| 2026-12-07 18:04:43 | Padiyathalawa (Maduru Oya) | 1.99 | 🟢 Normal | -0.111 |  |
| 2026-12-07 18:04:43 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.039 |  |
| 2026-12-07 18:04:25 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 18:04:16 | Moragaswewa (Deduru Oya) | 3.78 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 18:03:51 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 18:03:43 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-07 18:03:38 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.100 |  |
| 2026-12-07 18:03:12 | Hanwella (Kelani Ganga) | 2.58 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-07 18:02:47 | Kithulgala (Kelani Ganga) | 2.07 | 🟢 Normal | -0.116 |  |
| 2026-12-07 18:02:39 | Nakkala (Kumbukkan Oya) | 2.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 18:02:32 | Pitabeddara (Nilwala Ganga) | 1.68 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 18:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.19 | 🟢 Normal | -0.020 |  |
| 2026-12-07 18:02:19 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | -0.031 |  |
| 2026-12-07 18:02:14 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | -0.039 |  |
| 2026-12-07 18:02:12 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 18:02:12 | Siyambalanduwa (Heda Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-07 18:01:57 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.082 |  |
| 2026-12-07 18:01:50 | Giriulla (Maha Oya) | 4.25 | 🟢 Normal | 0.279 | 🔺 Rising |
| 2026-12-07 18:01:49 | Baddegama (Gin Ganga) | 2.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-07 18:01:38 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.129 |  |
| 2026-12-07 18:01:37 | Thaldena (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.070 |  |
| 2026-12-07 18:01:24 | Peradeniya (Mahaweli Ganga) | 4.16 | 🟢 Normal | -0.153 |  |
| 2026-12-07 18:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-07 18:00:35 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.033 |  |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 18:07:58 | Manampitiya (Mahaweli Ganga) | 5.20 | 🟠 Minor Flood | 0.018 | 🔺 Rising |
| 2026-12-07 18:04:25 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 18:22:28 | Horowpothana (Yan Oya) | 6.30 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-07 18:16:54 | Panadugama (Nilwala Ganga) | 5.72 | 🟡 Alert | -0.027 |  |
| 2026-12-07 18:18:38 | Galgamuwa (Mee Oya) | 2.14 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-07 18:01:50 | Giriulla (Maha Oya) | 4.25 | 🟢 Normal | 0.279 | 🔺 Rising |
| 2026-12-07 18:04:55 | Badalgama (Maha Oya) | 3.85 | 🟢 Normal | 0.258 | 🔺 Rising |
| 2026-12-07 18:05:47 | Glencourse (Kelani Ganga) | 11.45 | 🟢 Normal | 0.201 | 🔺 Rising |
| 2026-12-07 18:03:12 | Hanwella (Kelani Ganga) | 2.58 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-07 18:06:28 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-07 18:09:28 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-07 18:00:24 | Weraganthota (Mahaweli Ganga) | 3.10 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 18:02:32 | Pitabeddara (Nilwala Ganga) | 1.68 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 18:04:16 | Moragaswewa (Deduru Oya) | 3.78 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 18:05:22 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-07 18:02:39 | Nakkala (Kumbukkan Oya) | 2.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 18:02:12 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 18:01:49 | Baddegama (Gin Ganga) | 2.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 18:03:51 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-07 18:02:12 | Siyambalanduwa (Heda Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-07 18:08:40 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-07 18:03:43 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-07 18:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-07 18:09:26 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-07 18:05:13 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.019 |  |
| 2026-12-07 18:01:47 | Thanthirimale (Malwathu Oya) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-12-07 18:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.19 | 🟢 Normal | -0.020 |  |
| 2026-12-07 18:02:19 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | -0.031 |  |
| 2026-12-07 18:00:35 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.033 |  |
| 2026-12-07 18:02:14 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | -0.039 |  |
| 2026-12-07 18:04:43 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | -0.039 |  |
| 2026-12-07 18:01:37 | Thaldena (Mahaweli Ganga) | 1.39 | 🟢 Normal | -0.070 |  |
| 2026-12-07 18:01:57 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.082 |  |
| 2026-12-07 18:03:38 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.100 |  |
| 2026-12-07 18:04:43 | Padiyathalawa (Maduru Oya) | 1.99 | 🟢 Normal | -0.111 |  |
| 2026-12-07 18:02:47 | Kithulgala (Kelani Ganga) | 2.07 | 🟢 Normal | -0.116 |  |
| 2026-12-07 18:01:38 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.129 |  |
| 2026-12-07 18:01:24 | Peradeniya (Mahaweli Ganga) | 4.16 | 🟢 Normal | -0.153 |  |
| 2026-12-07 18:06:56 | Holombuwa (Kelani Ganga) | 2.50 | 🟢 Normal | -0.228 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)