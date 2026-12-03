# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_17:25:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,623 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 17:25:00 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | 0.320 | 🔺 Rising |
| 2026-12-03 17:21:31 | Panadugama (Nilwala Ganga) | 4.87 | 🟢 Normal | -0.032 |  |
| 2026-12-03 17:19:23 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:12:12 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-03 17:11:40 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-03 17:11:29 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.172 | 🔺 Rising |
| 2026-12-03 17:08:28 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | 0.184 | 🔺 Rising |
| 2026-12-03 17:08:04 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 17:07:02 | Badalgama (Maha Oya) | 3.42 | 🟢 Normal | -0.056 |  |
| 2026-12-03 17:06:33 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | -0.029 |  |
| 2026-12-03 17:06:08 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:05:48 | Thawalama (Gin Ganga) | 2.25 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-03 17:05:47 | Thawalama (Gin Ganga) | 2.21 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-03 17:05:39 | Katharagama (Menik Ganga) | 0.07 | 🟢 Normal | -0.028 |  |
| 2026-12-03 17:05:33 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-03 17:04:46 | Glencourse (Kelani Ganga) | 10.25 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-03 17:04:32 | Pitabeddara (Nilwala Ganga) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:04:31 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 17:04:14 | Weraganthota (Mahaweli Ganga) | -1.60 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-03 17:04:05 | Ellagawa (Kalu Ganga) | 5.80 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-03 17:04:03 | Giriulla (Maha Oya) | 2.21 | 🟢 Normal | -0.039 |  |
| 2026-12-03 17:04:02 | Baddegama (Gin Ganga) | 2.50 | 🟢 Normal | -0.032 |  |
| 2026-12-03 17:04:00 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | -0.061 |  |
| 2026-12-03 17:03:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.77 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-03 17:03:48 | Thalgahagoda (Nilwala Ganga) | 1.39 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-03 17:03:46 | Rathnapura (Kalu Ganga) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-03 17:03:38 | Dunamale (Aththanagalu Oya) | 3.08 | 🟢 Normal | -0.019 |  |
| 2026-12-03 17:03:29 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-03 17:03:25 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:03:17 | Putupaula (Kalu Ganga) | 1.14 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 17:03:10 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-03 17:02:41 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 17:02:27 | Manampitiya (Mahaweli Ganga) | 1.94 | 🟢 Normal | -0.021 |  |
| 2026-12-03 17:01:59 | Moraketiya (Walawe Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:01:55 | Yaka Wewa (Ma Oya) | 0.94 | 🟢 Normal | -0.040 |  |
| 2026-12-03 17:01:27 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:00:47 | Horowpothana (Yan Oya) | 4.38 | 🟢 Normal | -0.074 |  |
| 2026-12-03 17:00:25 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.031 |  |
| 2026-12-03 17:00:11 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 17:05:48 | Thawalama (Gin Ganga) | 2.25 | 🟢 Normal | 144.000 | 🔺 Rising |
| 2026-12-03 17:25:00 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | 0.320 | 🔺 Rising |
| 2026-12-03 17:08:28 | Padiyathalawa (Maduru Oya) | 1.55 | 🟢 Normal | 0.184 | 🔺 Rising |
| 2026-12-03 17:11:29 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.172 | 🔺 Rising |
| 2026-12-03 17:03:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.77 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-03 17:04:46 | Glencourse (Kelani Ganga) | 10.25 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-03 17:04:05 | Ellagawa (Kalu Ganga) | 5.80 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-03 17:05:33 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-03 17:11:40 | Thaldena (Mahaweli Ganga) | 0.54 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-03 17:03:10 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-03 17:12:12 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-03 17:04:14 | Weraganthota (Mahaweli Ganga) | -1.60 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-03 17:03:17 | Putupaula (Kalu Ganga) | 1.14 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-03 17:04:31 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 17:08:04 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-03 17:03:48 | Thalgahagoda (Nilwala Ganga) | 1.39 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-03 17:02:41 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 17:19:23 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:01:27 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:03:25 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:06:08 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:04:32 | Pitabeddara (Nilwala Ganga) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:01:59 | Moraketiya (Walawe Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:21:54 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-03 17:03:46 | Rathnapura (Kalu Ganga) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-03 16:03:46 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | -0.010 |  |
| 2026-12-03 17:03:38 | Dunamale (Aththanagalu Oya) | 3.08 | 🟢 Normal | -0.019 |  |
| 2026-12-03 17:03:29 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-03 17:02:27 | Manampitiya (Mahaweli Ganga) | 1.94 | 🟢 Normal | -0.021 |  |
| 2026-12-03 17:05:39 | Katharagama (Menik Ganga) | 0.07 | 🟢 Normal | -0.028 |  |
| 2026-12-03 17:06:33 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | -0.029 |  |
| 2026-12-03 17:00:25 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.031 |  |
| 2026-12-03 17:04:02 | Baddegama (Gin Ganga) | 2.50 | 🟢 Normal | -0.032 |  |
| 2026-12-03 17:21:31 | Panadugama (Nilwala Ganga) | 4.87 | 🟢 Normal | -0.032 |  |
| 2026-12-03 17:04:03 | Giriulla (Maha Oya) | 2.21 | 🟢 Normal | -0.039 |  |
| 2026-12-03 17:01:55 | Yaka Wewa (Ma Oya) | 0.94 | 🟢 Normal | -0.040 |  |
| 2026-12-03 17:07:02 | Badalgama (Maha Oya) | 3.42 | 🟢 Normal | -0.056 |  |
| 2026-12-03 17:04:00 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | -0.061 |  |
| 2026-12-03 17:00:47 | Horowpothana (Yan Oya) | 4.38 | 🟢 Normal | -0.074 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)