# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_21:14:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,731 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 21:14:00 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | -0.071 |  |
| 2026-12-13 21:10:57 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:10:56 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-13 21:09:55 | Rathnapura (Kalu Ganga) | 2.37 | 🟢 Normal | 0.194 | 🔺 Rising |
| 2026-12-13 21:09:04 | Hanwella (Kelani Ganga) | 1.76 | 🟢 Normal | -0.036 |  |
| 2026-12-13 21:08:41 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:06:29 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-13 21:06:20 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:06:17 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 21:06:17 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | -0.125 |  |
| 2026-12-13 21:05:49 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | -0.019 |  |
| 2026-12-13 21:05:24 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | -0.011 |  |
| 2026-12-13 21:04:31 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:04:27 | Badalgama (Maha Oya) | 3.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:04:26 | Glencourse (Kelani Ganga) | 10.59 | 🟢 Normal | 0.272 | 🔺 Rising |
| 2026-12-13 21:04:24 | Thaldena (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.374 | 🔺 Rising |
| 2026-12-13 21:04:06 | Deraniyagala (Kelani Ganga) | 0.88 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-13 21:03:28 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-13 21:03:26 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 21:03:25 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:03:23 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-13 21:03:20 | Manampitiya (Mahaweli Ganga) | 3.95 | 🟡 Alert | -0.102 |  |
| 2026-12-13 21:02:58 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:02:41 | Dunamale (Aththanagalu Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-13 21:02:17 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:02:01 | Panadugama (Nilwala Ganga) | 3.32 | 🟢 Normal | -0.031 |  |
| 2026-12-13 21:01:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.74 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-13 21:01:47 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.065 |  |
| 2026-12-13 21:01:47 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:01:41 | Magura (Kalu Ganga) | 3.18 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-12-13 21:01:39 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.078 |  |
| 2026-12-13 21:01:36 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.045 |  |
| 2026-12-13 21:01:33 | Moragaswewa (Deduru Oya) | 3.97 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 21:01:17 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:00:35 | Thalgahagoda (Nilwala Ganga) | 0.67 | 🟢 Normal | -0.050 |  |
| 2026-12-13 21:00:15 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 21:03:20 | Manampitiya (Mahaweli Ganga) | 3.95 | 🟡 Alert | -0.102 |  |
| 2026-12-13 21:04:24 | Thaldena (Mahaweli Ganga) | 1.41 | 🟢 Normal | 0.374 | 🔺 Rising |
| 2026-12-13 21:04:26 | Glencourse (Kelani Ganga) | 10.59 | 🟢 Normal | 0.272 | 🔺 Rising |
| 2026-12-13 21:09:55 | Rathnapura (Kalu Ganga) | 2.37 | 🟢 Normal | 0.194 | 🔺 Rising |
| 2026-12-13 21:04:06 | Deraniyagala (Kelani Ganga) | 0.88 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-13 21:10:56 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2026-12-13 21:01:41 | Magura (Kalu Ganga) | 3.18 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-12-13 21:03:28 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-13 21:01:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.74 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 21:01:33 | Moragaswewa (Deduru Oya) | 3.97 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 21:03:23 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-13 21:03:26 | Giriulla (Maha Oya) | 1.80 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 21:06:17 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 21:01:36 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:00:15 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:02:17 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:04:31 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:03:25 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:01:47 | Siyambalanduwa (Heda Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:04:27 | Badalgama (Maha Oya) | 3.07 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:08:41 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:10:57 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:06:20 | Urawa (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:01:17 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 21:02:41 | Dunamale (Aththanagalu Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-13 21:05:24 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | -0.011 |  |
| 2026-12-13 21:05:49 | Ellagawa (Kalu Ganga) | 5.40 | 🟢 Normal | -0.019 |  |
| 2026-12-13 21:06:29 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-13 21:02:01 | Panadugama (Nilwala Ganga) | 3.32 | 🟢 Normal | -0.031 |  |
| 2026-12-13 21:09:04 | Hanwella (Kelani Ganga) | 1.76 | 🟢 Normal | -0.036 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-13 21:01:34 | Nawalapitiya (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.045 |  |
| 2026-12-13 21:00:35 | Thalgahagoda (Nilwala Ganga) | 0.67 | 🟢 Normal | -0.050 |  |
| 2026-12-13 21:01:47 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.065 |  |
| 2026-12-13 21:14:00 | Putupaula (Kalu Ganga) | 0.62 | 🟢 Normal | -0.071 |  |
| 2026-12-13 21:01:39 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | -0.078 |  |
| 2026-12-13 21:06:17 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | -0.125 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)