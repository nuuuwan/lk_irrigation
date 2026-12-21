# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--21_17:24:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **348,746 measurements** from **39** stations.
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
| 2026-12-21 17:24:00 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | -0.028 |  |
| 2026-12-21 17:18:47 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:17:20 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | -0.009 |  |
| 2026-12-21 17:16:16 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:14:59 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:13:07 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-21 17:12:47 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-21 17:10:36 | Magura (Kalu Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:08:46 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-21 17:06:59 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-21 17:06:25 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:06:16 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:06:10 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:05:41 | Manampitiya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.020 |  |
| 2026-12-21 17:05:23 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-21 17:05:23 | Glencourse (Kelani Ganga) | 9.43 | 🟢 Normal | -0.039 |  |
| 2026-12-21 17:05:13 | Baddegama (Gin Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-21 17:04:40 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:04:24 | Badalgama (Maha Oya) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:03:57 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 17:03:46 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:03:46 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | -0.030 |  |
| 2026-12-21 17:03:34 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:03:20 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:03:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.02 | 🟢 Normal | -0.020 |  |
| 2026-12-21 17:03:01 | Ellagawa (Kalu Ganga) | 4.61 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:02:53 | Giriulla (Maha Oya) | 1.29 | 🟢 Normal | -0.011 |  |
| 2026-12-21 17:02:41 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:02:38 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:02:29 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.040 |  |
| 2026-12-21 17:02:24 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 17:02:05 | Hanwella (Kelani Ganga) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 17:02:03 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:01:55 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:01:19 | Putupaula (Kalu Ganga) | 0.33 | 🟢 Normal | -0.042 |  |
| 2026-12-21 17:01:10 | Nakkala (Kumbukkan Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:01:08 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:00:53 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:00:16 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-21 17:06:59 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-21 17:13:07 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-21 17:08:46 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-21 17:03:57 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 17:02:05 | Hanwella (Kelani Ganga) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 17:02:24 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-21 17:00:16 | Wellawaya (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:01:10 | Nakkala (Kumbukkan Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:00:53 | Nawalapitiya (Mahaweli Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:02:03 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:18:47 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:03:20 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:10:36 | Magura (Kalu Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:03:46 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:03:01 | Ellagawa (Kalu Ganga) | 4.61 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:16:16 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:01:08 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:02:38 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:03:34 | Siyambalanduwa (Heda Oya) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:14:59 | Dunamale (Aththanagalu Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:02:41 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:04:24 | Badalgama (Maha Oya) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:06:16 | Holombuwa (Kelani Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:04:40 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:01:55 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:06:10 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:06:25 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-21 17:17:20 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | -0.009 |  |
| 2026-12-21 17:05:23 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-21 17:05:13 | Baddegama (Gin Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-21 17:12:47 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-21 17:02:53 | Giriulla (Maha Oya) | 1.29 | 🟢 Normal | -0.011 |  |
| 2026-12-21 17:03:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.02 | 🟢 Normal | -0.020 |  |
| 2026-12-21 17:05:41 | Manampitiya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.020 |  |
| 2026-12-21 17:24:00 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | -0.028 |  |
| 2026-12-21 17:03:46 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | -0.030 |  |
| 2026-12-21 17:05:23 | Glencourse (Kelani Ganga) | 9.43 | 🟢 Normal | -0.039 |  |
| 2026-12-21 17:02:29 | Deraniyagala (Kelani Ganga) | 0.48 | 🟢 Normal | -0.040 |  |
| 2026-12-21 17:01:19 | Putupaula (Kalu Ganga) | 0.33 | 🟢 Normal | -0.042 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)