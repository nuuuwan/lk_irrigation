# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_09:27:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,303 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 09:27:43 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | 0.000 |  |
| 2026-12-03 09:12:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 09:11:39 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-03 09:10:43 | Magura (Kalu Ganga) | 3.40 | 🟢 Normal | -0.136 |  |
| 2026-12-03 09:08:27 | Thawalama (Gin Ganga) | 2.09 | 🟢 Normal | -0.095 |  |
| 2026-12-03 09:08:04 | Badalgama (Maha Oya) | 4.00 | 🟢 Normal | -0.049 |  |
| 2026-12-03 09:06:55 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | 0.000 |  |
| 2026-12-03 09:06:46 | Thanthirimale (Malwathu Oya) | 2.42 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-03 09:06:45 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.031 |  |
| 2026-12-03 09:06:26 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:06:10 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | 0.000 |  |
| 2026-12-03 09:05:31 | Dunamale (Aththanagalu Oya) | 3.52 | 🟡 Alert | -0.038 |  |
| 2026-12-03 09:05:25 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:04:43 | Ellagawa (Kalu Ganga) | 6.06 | 🟢 Normal | -0.039 |  |
| 2026-12-03 09:04:40 | Glencourse (Kelani Ganga) | 10.62 | 🟢 Normal | -0.131 |  |
| 2026-12-03 09:04:31 | Moraketiya (Walawe Ganga) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-03 09:04:20 | Kithulgala (Kelani Ganga) | 1.27 | 🟢 Normal | -0.316 |  |
| 2026-12-03 09:04:13 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.013 |  |
| 2026-12-03 09:03:47 | Hanwella (Kelani Ganga) | 3.23 | 🟢 Normal | -0.099 |  |
| 2026-12-03 09:03:42 | Holombuwa (Kelani Ganga) | 0.93 | 🟢 Normal | -0.025 |  |
| 2026-12-03 09:03:26 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:03:23 | Thanamalwila (Kirindi Oya) | 1.59 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-03 09:03:15 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.020 |  |
| 2026-12-03 09:03:08 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 09:02:59 | Weraganthota (Mahaweli Ganga) | -1.79 | 🟢 Normal | -0.051 |  |
| 2026-12-03 09:02:42 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:02:41 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 09:02:31 | Giriulla (Maha Oya) | 2.65 | 🟢 Normal | -0.117 |  |
| 2026-12-03 09:02:23 | Siyambalanduwa (Heda Oya) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-03 09:02:18 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:02:18 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 09:02:12 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 09:01:58 | Manampitiya (Mahaweli Ganga) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:01:29 | Yaka Wewa (Ma Oya) | 1.42 | 🟢 Normal | -0.286 |  |
| 2026-12-03 09:01:12 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:01:09 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | -0.024 |  |
| 2026-12-03 09:01:08 | Nagalagam Street (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:01:02 | Horowpothana (Yan Oya) | 4.72 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:00:51 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 09:27:43 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | 0.000 |  |
| 2026-12-03 09:05:31 | Dunamale (Aththanagalu Oya) | 3.52 | 🟡 Alert | -0.038 |  |
| 2026-12-03 09:03:23 | Thanamalwila (Kirindi Oya) | 1.59 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-03 09:02:41 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 09:06:46 | Thanthirimale (Malwathu Oya) | 2.42 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-03 09:11:39 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-03 09:02:18 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 09:03:08 | Moragaswewa (Deduru Oya) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 09:02:12 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 09:12:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 08:12:51 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:01:02 | Horowpothana (Yan Oya) | 4.72 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:06:26 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:01:08 | Nagalagam Street (Kelani Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:03:26 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:05:25 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:01:58 | Manampitiya (Mahaweli Ganga) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:02:42 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:02:18 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-03 09:04:31 | Moraketiya (Walawe Ganga) | 1.79 | 🟢 Normal | -0.010 |  |
| 2026-12-03 09:02:23 | Siyambalanduwa (Heda Oya) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-03 09:00:51 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.011 |  |
| 2026-12-03 09:04:13 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.013 |  |
| 2026-12-03 09:03:15 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.020 |  |
| 2026-12-03 08:02:38 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-03 09:01:09 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | -0.024 |  |
| 2026-12-03 09:03:42 | Holombuwa (Kelani Ganga) | 0.93 | 🟢 Normal | -0.025 |  |
| 2026-12-03 09:06:45 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.031 |  |
| 2026-12-03 09:04:43 | Ellagawa (Kalu Ganga) | 6.06 | 🟢 Normal | -0.039 |  |
| 2026-12-03 09:08:04 | Badalgama (Maha Oya) | 4.00 | 🟢 Normal | -0.049 |  |
| 2026-12-03 09:02:59 | Weraganthota (Mahaweli Ganga) | -1.79 | 🟢 Normal | -0.051 |  |
| 2026-12-03 09:08:27 | Thawalama (Gin Ganga) | 2.09 | 🟢 Normal | -0.095 |  |
| 2026-12-03 09:03:47 | Hanwella (Kelani Ganga) | 3.23 | 🟢 Normal | -0.099 |  |
| 2026-12-03 09:02:31 | Giriulla (Maha Oya) | 2.65 | 🟢 Normal | -0.117 |  |
| 2026-12-03 09:04:40 | Glencourse (Kelani Ganga) | 10.62 | 🟢 Normal | -0.131 |  |
| 2026-12-03 09:10:43 | Magura (Kalu Ganga) | 3.40 | 🟢 Normal | -0.136 |  |
| 2026-12-03 08:01:58 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.192 |  |
| 2026-12-03 09:01:29 | Yaka Wewa (Ma Oya) | 1.42 | 🟢 Normal | -0.286 |  |
| 2026-12-03 09:04:20 | Kithulgala (Kelani Ganga) | 1.27 | 🟢 Normal | -0.316 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)