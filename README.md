# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_18:33:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,663 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 18:33:02 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:13:00 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:10:01 | Thawalama (Gin Ganga) | 2.38 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-03 18:08:13 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 18:06:31 | Thalgahagoda (Nilwala Ganga) | 1.40 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-03 18:05:38 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-03 18:05:32 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | -0.031 |  |
| 2026-12-03 18:05:28 | Baddegama (Gin Ganga) | 2.49 | 🟢 Normal | -0.010 |  |
| 2026-12-03 18:04:48 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:29 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:28 | Padiyathalawa (Maduru Oya) | 1.94 | 🟢 Normal | 0.418 | 🔺 Rising |
| 2026-12-03 18:04:23 | Horowpothana (Yan Oya) | 4.32 | 🟢 Normal | -0.057 |  |
| 2026-12-03 18:04:13 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 18:04:11 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:08 | Glencourse (Kelani Ganga) | 10.97 | 🟢 Normal | 0.728 | 🔺 Rising |
| 2026-12-03 18:04:05 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | -0.057 |  |
| 2026-12-03 18:03:54 | Manampitiya (Mahaweli Ganga) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:03:49 | Rathnapura (Kalu Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:03:36 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-03 18:03:03 | Katharagama (Menik Ganga) | 0.06 | 🟢 Normal | -0.010 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |
| 2026-12-03 18:02:53 | Badalgama (Maha Oya) | 3.39 | 🟢 Normal | -0.032 |  |
| 2026-12-03 18:02:47 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-03 18:02:42 | Giriulla (Maha Oya) | 2.19 | 🟢 Normal | -0.020 |  |
| 2026-12-03 18:02:41 | Thaldena (Mahaweli Ganga) | 0.60 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-03 18:02:36 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | -0.041 |  |
| 2026-12-03 18:02:35 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:02:27 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.012 |  |
| 2026-12-03 18:02:19 | Nakkala (Kumbukkan Oya) | 1.00 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-03 18:02:19 | Dunamale (Aththanagalu Oya) | 3.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 18:02:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.83 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-03 18:02:04 | Pitabeddara (Nilwala Ganga) | 2.22 | 🟢 Normal | -0.031 |  |
| 2026-12-03 18:01:41 | Moraketiya (Walawe Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:01:36 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-12-03 18:01:20 | Yaka Wewa (Ma Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-03 18:00:44 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:00:41 | Putupaula (Kalu Ganga) | 1.16 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 17:58:50 | Thanthirimale (Malwathu Oya) | 2.33 | 🟢 Normal | -0.142 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 18:06:31 | Thalgahagoda (Nilwala Ganga) | 1.40 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-03 18:04:08 | Glencourse (Kelani Ganga) | 10.97 | 🟢 Normal | 0.728 | 🔺 Rising |
| 2026-12-03 18:04:28 | Padiyathalawa (Maduru Oya) | 1.94 | 🟢 Normal | 0.418 | 🔺 Rising |
| 2026-12-03 17:25:00 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | 0.320 | 🔺 Rising |
| 2026-12-03 18:01:36 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-12-03 18:10:01 | Thawalama (Gin Ganga) | 2.38 | 🟢 Normal | 0.121 | 🔺 Rising |
| 2026-12-03 18:03:36 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-03 18:02:47 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-03 18:02:41 | Thaldena (Mahaweli Ganga) | 0.60 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-03 18:02:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.83 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-03 18:02:19 | Nakkala (Kumbukkan Oya) | 1.00 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-03 18:08:13 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 18:04:13 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 18:05:38 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 18:00:41 | Putupaula (Kalu Ganga) | 1.16 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 18:02:19 | Dunamale (Aththanagalu Oya) | 3.10 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 18:04:11 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:29 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:02:35 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:33:02 | Panadugama (Nilwala Ganga) | 4.98 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:00:44 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:01:41 | Moraketiya (Walawe Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:03:54 | Manampitiya (Mahaweli Ganga) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:03:49 | Rathnapura (Kalu Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:48 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 18:05:28 | Baddegama (Gin Ganga) | 2.49 | 🟢 Normal | -0.010 |  |
| 2026-12-03 18:01:20 | Yaka Wewa (Ma Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-03 18:03:03 | Katharagama (Menik Ganga) | 0.06 | 🟢 Normal | -0.010 |  |
| 2026-12-03 18:02:27 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.012 |  |
| 2026-12-03 18:02:42 | Giriulla (Maha Oya) | 2.19 | 🟢 Normal | -0.020 |  |
| 2026-12-03 18:05:32 | Thanamalwila (Kirindi Oya) | 1.39 | 🟢 Normal | -0.031 |  |
| 2026-12-03 18:02:04 | Pitabeddara (Nilwala Ganga) | 2.22 | 🟢 Normal | -0.031 |  |
| 2026-12-03 18:02:53 | Badalgama (Maha Oya) | 3.39 | 🟢 Normal | -0.032 |  |
| 2026-12-03 18:02:36 | Hanwella (Kelani Ganga) | 2.42 | 🟢 Normal | -0.041 |  |
| 2026-12-03 18:04:23 | Horowpothana (Yan Oya) | 4.32 | 🟢 Normal | -0.057 |  |
| 2026-12-03 18:04:05 | Kithulgala (Kelani Ganga) | 1.89 | 🟢 Normal | -0.057 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)