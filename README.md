# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_16:23:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,584 measurements** from **39** stations.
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
| 2026-12-03 16:23:18 | Thalgahagoda (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:21:54 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:13:23 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:12:22 | Pitabeddara (Nilwala Ganga) | 2.25 | 🟢 Normal | 0.442 | 🔺 Rising |
| 2026-12-03 16:09:58 | Magura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.046 |  |
| 2026-12-03 16:08:47 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-03 16:08:44 | Peradeniya (Mahaweli Ganga) | 2.43 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-03 16:07:27 | Baddegama (Gin Ganga) | 2.53 | 🟢 Normal | -0.021 |  |
| 2026-12-03 16:05:46 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.060 |  |
| 2026-12-03 16:05:07 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:05:05 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:04:57 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:04:55 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:04:48 | Hanwella (Kelani Ganga) | 2.52 | 🟢 Normal | -0.048 |  |
| 2026-12-03 16:04:43 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | -0.029 |  |
| 2026-12-03 16:04:31 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-03 16:04:16 | Weraganthota (Mahaweli Ganga) | -1.66 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 16:04:06 | Horowpothana (Yan Oya) | 4.45 | 🟢 Normal | 240.000 | 🔺 Rising |
| 2026-12-03 16:04:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.65 | 🟢 Normal | -0.049 |  |
| 2026-12-03 16:03:46 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | -0.010 |  |
| 2026-12-03 16:03:36 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | 240.000 | 🔺 Rising |
| 2026-12-03 16:03:28 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 16:03:08 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.214 | 🔺 Rising |
| 2026-12-03 16:03:06 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-03 16:03:03 | Badalgama (Maha Oya) | 3.48 | 🟢 Normal | -0.030 |  |
| 2026-12-03 16:02:58 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-12-03 16:02:33 | Putupaula (Kalu Ganga) | 1.10 | 🟢 Normal | -0.030 |  |
| 2026-12-03 16:02:24 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:02:15 | Katharagama (Menik Ganga) | 0.10 | 🟢 Normal | -0.113 |  |
| 2026-12-03 16:02:13 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-03 16:01:58 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:01:55 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 16:01:49 | Giriulla (Maha Oya) | 2.25 | 🟢 Normal | -0.032 |  |
| 2026-12-03 16:01:47 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:01:44 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 16:01:33 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:01:30 | Moraketiya (Walawe Ganga) | 1.19 | 🟢 Normal | -0.081 |  |
| 2026-12-03 16:01:24 | Dunamale (Aththanagalu Oya) | 3.10 | 🟢 Normal | -0.050 |  |
| 2026-12-03 16:01:18 | Yaka Wewa (Ma Oya) | 0.98 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 16:04:06 | Horowpothana (Yan Oya) | 4.45 | 🟢 Normal | 240.000 | 🔺 Rising |
| 2026-12-03 16:12:22 | Pitabeddara (Nilwala Ganga) | 2.25 | 🟢 Normal | 0.442 | 🔺 Rising |
| 2026-12-03 15:05:32 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-03 16:03:08 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.214 | 🔺 Rising |
| 2026-12-03 16:08:47 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-03 16:04:31 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-03 16:04:16 | Weraganthota (Mahaweli Ganga) | -1.66 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 16:01:44 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 16:08:44 | Peradeniya (Mahaweli Ganga) | 2.43 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-03 16:03:28 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 16:13:23 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:04:55 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:01:47 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:04:57 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:01:33 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:05:05 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:02:24 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:23:18 | Thalgahagoda (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:21:54 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:05:07 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 16:02:58 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-12-03 16:01:55 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-03 16:03:46 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:11:51 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | -0.019 |  |
| 2026-12-03 16:03:06 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.020 |  |
| 2026-12-03 16:01:18 | Yaka Wewa (Ma Oya) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-03 16:02:13 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-03 16:07:27 | Baddegama (Gin Ganga) | 2.53 | 🟢 Normal | -0.021 |  |
| 2026-12-03 16:04:43 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | -0.029 |  |
| 2026-12-03 16:02:33 | Putupaula (Kalu Ganga) | 1.10 | 🟢 Normal | -0.030 |  |
| 2026-12-03 16:03:03 | Badalgama (Maha Oya) | 3.48 | 🟢 Normal | -0.030 |  |
| 2026-12-03 16:01:49 | Giriulla (Maha Oya) | 2.25 | 🟢 Normal | -0.032 |  |
| 2026-12-03 16:09:58 | Magura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.046 |  |
| 2026-12-03 16:04:48 | Hanwella (Kelani Ganga) | 2.52 | 🟢 Normal | -0.048 |  |
| 2026-12-03 16:04:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.65 | 🟢 Normal | -0.049 |  |
| 2026-12-03 16:01:24 | Dunamale (Aththanagalu Oya) | 3.10 | 🟢 Normal | -0.050 |  |
| 2026-12-03 16:05:46 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.060 |  |
| 2026-12-03 16:01:30 | Moraketiya (Walawe Ganga) | 1.19 | 🟢 Normal | -0.081 |  |
| 2026-12-03 16:02:15 | Katharagama (Menik Ganga) | 0.10 | 🟢 Normal | -0.113 |  |

## River Water Level Charts by Station

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)