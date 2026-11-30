# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_03:28:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,288 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 03:28:25 | Dunamale (Aththanagalu Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:17:59 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:17:15 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:16:18 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-01 03:11:28 | Thalgahagoda (Nilwala Ganga) | 1.47 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-01 03:10:53 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:10:46 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | -0.009 |  |
| 2026-12-01 03:09:26 | Hanwella (Kelani Ganga) | 1.64 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-01 03:07:59 | Baddegama (Gin Ganga) | 1.93 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-01 03:07:06 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:06:41 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:06:19 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:04:45 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:04:20 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:04:19 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:03:58 | Badalgama (Maha Oya) | 2.73 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:03:58 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:03:54 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 03:03:35 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-01 03:03:00 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:02:58 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:02:40 | Giriulla (Maha Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-01 03:02:26 | Manampitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-01 03:02:10 | Horowpothana (Yan Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:02:10 | Peradeniya (Mahaweli Ganga) | 2.59 | 🟢 Normal | -0.150 |  |
| 2026-12-01 03:02:06 | Thaldena (Mahaweli Ganga) | 0.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 03:02:04 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 03:01:54 | Moragaswewa (Deduru Oya) | 0.80 | 🟢 Normal | -0.020 |  |
| 2026-12-01 03:01:43 | Thawalama (Gin Ganga) | 2.35 | 🟢 Normal | -0.020 |  |
| 2026-12-01 03:01:39 | Panadugama (Nilwala Ganga) | 4.97 | 🟢 Normal | -0.022 |  |
| 2026-12-01 03:01:27 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-01 03:01:12 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | -0.040 |  |
| 2026-12-01 03:01:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 03:00:19 | Padiyathalawa (Maduru Oya) | 0.41 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 03:11:28 | Thalgahagoda (Nilwala Ganga) | 1.47 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-01 01:06:11 | Magura (Kalu Ganga) | 3.10 | 🟢 Normal | 0.186 | 🔺 Rising |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-01 03:01:27 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-01 03:03:35 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.063 | 🔺 Rising |
| 2026-12-01 03:07:59 | Baddegama (Gin Ganga) | 1.93 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-01 03:03:54 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 03:01:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 03:02:06 | Thaldena (Mahaweli Ganga) | 0.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 03:02:04 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 03:09:26 | Hanwella (Kelani Ganga) | 1.64 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-01 03:16:18 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-01 03:03:58 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:07:06 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:02:10 | Horowpothana (Yan Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:06:19 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:10:53 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:17:59 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:02:58 | Siyambalanduwa (Heda Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:28:25 | Dunamale (Aththanagalu Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:03:00 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:03:58 | Badalgama (Maha Oya) | 2.73 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:04:19 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:17:15 | Rathnapura (Kalu Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:04:45 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-01 03:10:46 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | -0.009 |  |
| 2026-12-01 00:05:19 | Pitabeddara (Nilwala Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-01 03:00:19 | Padiyathalawa (Maduru Oya) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-01 03:02:40 | Giriulla (Maha Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:04:35 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-01 03:02:26 | Manampitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.020 |  |
| 2026-12-01 00:06:08 | Putupaula (Kalu Ganga) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-01 03:01:54 | Moragaswewa (Deduru Oya) | 0.80 | 🟢 Normal | -0.020 |  |
| 2026-12-01 03:01:43 | Thawalama (Gin Ganga) | 2.35 | 🟢 Normal | -0.020 |  |
| 2026-12-01 03:01:39 | Panadugama (Nilwala Ganga) | 4.97 | 🟢 Normal | -0.022 |  |
| 2026-12-01 03:01:12 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | -0.040 |  |
| 2026-12-01 03:02:10 | Peradeniya (Mahaweli Ganga) | 2.59 | 🟢 Normal | -0.150 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)