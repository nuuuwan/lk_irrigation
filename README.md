# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_01:29:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,225 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 01:29:56 | Dunamale (Aththanagalu Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:27:36 | Panadugama (Nilwala Ganga) | 5.02 | 🟡 Alert | -0.028 |  |
| 2026-12-01 01:09:55 | Baddegama (Gin Ganga) | 1.82 | 🟢 Normal | -0.019 |  |
| 2026-12-01 01:09:53 | Horowpothana (Yan Oya) | 1.94 | 🟢 Normal | -0.009 |  |
| 2026-12-01 01:08:56 | Rathnapura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.037 |  |
| 2026-12-01 01:08:32 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-01 01:06:48 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.034 |  |
| 2026-12-01 01:06:29 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:06:21 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.003 |  |
| 2026-12-01 01:06:11 | Magura (Kalu Ganga) | 3.10 | 🟢 Normal | 0.186 | 🔺 Rising |
| 2026-12-01 01:05:57 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:05:23 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:04:44 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.029 |  |
| 2026-12-01 01:04:35 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:02:59 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:02:55 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:02:54 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-01 01:02:36 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | -0.043 |  |
| 2026-12-01 01:02:29 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-01 01:02:26 | Giriulla (Maha Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:02:17 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:02:15 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:02:06 | Badalgama (Maha Oya) | 2.74 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:01:45 | Ellagawa (Kalu Ganga) | 5.58 | 🟢 Normal | -0.020 |  |
| 2026-12-01 01:01:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.44 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:01:05 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:00:40 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.020 |  |
| 2026-12-01 01:00:28 | Peradeniya (Mahaweli Ganga) | 2.69 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-01 01:00:17 | Padiyathalawa (Maduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:00:17 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:00:12 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 01:02:54 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-01 01:27:36 | Panadugama (Nilwala Ganga) | 5.02 | 🟡 Alert | -0.028 |  |
| 2026-12-01 01:06:11 | Magura (Kalu Ganga) | 3.10 | 🟢 Normal | 0.186 | 🔺 Rising |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-01 01:02:29 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-01 01:00:28 | Peradeniya (Mahaweli Ganga) | 2.69 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-01 01:08:32 | Hanwella (Kelani Ganga) | 1.61 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-01 01:06:21 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.003 |  |
| 2026-12-01 01:00:17 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:01:05 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:02:55 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:03:37 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:06:29 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:00:17 | Padiyathalawa (Maduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:02:15 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:03:18 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:29:56 | Dunamale (Aththanagalu Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:00:12 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:05:57 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:06:13 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:02:17 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:01:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.44 | 🟢 Normal | 0.000 |  |
| 2026-12-01 01:09:53 | Horowpothana (Yan Oya) | 1.94 | 🟢 Normal | -0.009 |  |
| 2026-12-01 01:05:23 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-01 00:05:19 | Pitabeddara (Nilwala Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:02:59 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:02:06 | Badalgama (Maha Oya) | 2.74 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:04:35 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:02:26 | Giriulla (Maha Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-01 01:09:55 | Baddegama (Gin Ganga) | 1.82 | 🟢 Normal | -0.019 |  |
| 2026-12-01 00:06:08 | Putupaula (Kalu Ganga) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-01 01:01:45 | Ellagawa (Kalu Ganga) | 5.58 | 🟢 Normal | -0.020 |  |
| 2026-12-01 01:00:40 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.020 |  |
| 2026-12-01 01:04:44 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.029 |  |
| 2026-12-01 01:06:48 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.034 |  |
| 2026-12-01 01:08:56 | Rathnapura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.037 |  |
| 2026-12-01 01:02:36 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | -0.043 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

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

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)