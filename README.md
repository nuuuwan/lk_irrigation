# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_16:28:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,902 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 16:28:21 | Panadugama (Nilwala Ganga) | 5.51 | 🟡 Alert | -0.040 |  |
| 2026-11-30 16:26:41 | Horowpothana (Yan Oya) | 2.00 | 🟢 Normal | -0.007 |  |
| 2026-11-30 16:19:23 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.052 |  |
| 2026-11-30 16:17:01 | Baddegama (Gin Ganga) | 2.00 | 🟢 Normal | -0.034 |  |
| 2026-11-30 16:12:19 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-11-30 16:10:00 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.009 |  |
| 2026-11-30 16:09:52 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:09:16 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:08:14 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-11-30 16:06:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.66 | 🟢 Normal | -0.037 |  |
| 2026-11-30 16:06:11 | Galgamuwa (Mee Oya) | 0.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:05:46 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:05:19 | Manampitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-11-30 16:05:07 | Weraganthota (Mahaweli Ganga) | -2.43 | 🟢 Normal | -0.112 |  |
| 2026-11-30 16:04:54 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | -0.019 |  |
| 2026-11-30 16:04:29 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | -0.081 |  |
| 2026-11-30 16:04:17 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.058 |  |
| 2026-11-30 16:04:13 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:04:12 | Rathnapura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.045 |  |
| 2026-11-30 16:03:51 | Badalgama (Maha Oya) | 2.82 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:03:48 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | -0.240 |  |
| 2026-11-30 16:03:39 | Peradeniya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 16:03:35 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 16:03:16 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:03:10 | Hanwella (Kelani Ganga) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-11-30 16:02:49 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:02:44 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-11-30 16:02:28 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.012 |  |
| 2026-11-30 16:02:24 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.031 |  |
| 2026-11-30 16:02:24 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:02:11 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:02:09 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:02:03 | Pitabeddara (Nilwala Ganga) | 1.59 | 🟢 Normal | -0.032 |  |
| 2026-11-30 16:01:54 | Thanthirimale (Malwathu Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:01:50 | Thaldena (Mahaweli Ganga) | 0.45 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:01:21 | Dunamale (Aththanagalu Oya) | 2.28 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:01:11 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:00:24 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-11-30 15:59:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 16:03:35 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 16:28:21 | Panadugama (Nilwala Ganga) | 5.51 | 🟡 Alert | -0.040 |  |
| 2026-11-30 16:12:19 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-11-30 16:05:19 | Manampitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-11-30 16:02:44 | Putupaula (Kalu Ganga) | 1.07 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-11-30 16:03:39 | Peradeniya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 16:08:14 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-11-30 16:02:24 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:02:11 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:04:13 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:06:11 | Galgamuwa (Mee Oya) | 0.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:09:52 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:01:11 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 15:59:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:03:16 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:03:51 | Badalgama (Maha Oya) | 2.82 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:09:16 | Holombuwa (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:02:09 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.000 |  |
| 2026-11-30 16:26:41 | Horowpothana (Yan Oya) | 2.00 | 🟢 Normal | -0.007 |  |
| 2026-11-30 16:10:00 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.009 |  |
| 2026-11-30 16:02:49 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:01:54 | Thanthirimale (Malwathu Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:05:46 | Thanamalwila (Kirindi Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:01:21 | Dunamale (Aththanagalu Oya) | 2.28 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:00:24 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:01:50 | Thaldena (Mahaweli Ganga) | 0.45 | 🟢 Normal | -0.010 |  |
| 2026-11-30 16:02:28 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.012 |  |
| 2026-11-30 16:04:54 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | -0.019 |  |
| 2026-11-30 16:03:10 | Hanwella (Kelani Ganga) | 1.81 | 🟢 Normal | -0.020 |  |
| 2026-11-30 16:02:24 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.031 |  |
| 2026-11-30 16:02:03 | Pitabeddara (Nilwala Ganga) | 1.59 | 🟢 Normal | -0.032 |  |
| 2026-11-30 16:17:01 | Baddegama (Gin Ganga) | 2.00 | 🟢 Normal | -0.034 |  |
| 2026-11-30 16:06:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.66 | 🟢 Normal | -0.037 |  |
| 2026-11-30 16:04:12 | Rathnapura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.045 |  |
| 2026-11-30 16:19:23 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.052 |  |
| 2026-11-30 16:04:17 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.058 |  |
| 2026-11-30 16:04:29 | Glencourse (Kelani Ganga) | 9.94 | 🟢 Normal | -0.081 |  |
| 2026-11-30 16:05:07 | Weraganthota (Mahaweli Ganga) | -2.43 | 🟢 Normal | -0.112 |  |
| 2026-11-30 16:03:48 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | -0.240 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)