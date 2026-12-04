# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_23:19:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,728 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **14** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 23:19:45 | Panadugama (Nilwala Ganga) | 5.25 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-04 23:13:34 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 23:12:33 | Magura (Kalu Ganga) | 4.53 | 🟡 Alert | -0.021 |  |
| 2026-12-04 23:10:44 | Dunamale (Aththanagalu Oya) | 2.28 | 🟢 Normal | -0.018 |  |
| 2026-12-04 23:09:36 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 23:09:30 | Giriulla (Maha Oya) | 1.56 | 🟢 Normal | -0.020 |  |
| 2026-12-04 23:09:02 | Pitabeddara (Nilwala Ganga) | 1.70 | 🟢 Normal | -0.048 |  |
| 2026-12-04 23:08:50 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:08:18 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:07:32 | Ellagawa (Kalu Ganga) | 5.47 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-04 23:06:25 | Manampitiya (Mahaweli Ganga) | 2.25 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-04 23:06:00 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:05:58 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:05:41 | Hanwella (Kelani Ganga) | 1.98 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 23:19:45 | Panadugama (Nilwala Ganga) | 5.25 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-04 23:02:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | 0.012 | 🔺 Rising |
| 2026-12-04 23:13:34 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 23:12:33 | Magura (Kalu Ganga) | 4.53 | 🟡 Alert | -0.021 |  |
| 2026-12-04 23:02:28 | Thawalama (Gin Ganga) | 3.30 | 🟢 Normal | 0.461 | 🔺 Rising |
| 2026-12-04 23:04:33 | Peradeniya (Mahaweli Ganga) | 2.68 | 🟢 Normal | 0.352 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-04 23:01:22 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-04 23:06:25 | Manampitiya (Mahaweli Ganga) | 2.25 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-04 20:15:26 | Baddegama (Gin Ganga) | 2.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-04 23:07:32 | Ellagawa (Kalu Ganga) | 5.47 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-04 23:03:46 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-04 23:01:13 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 23:04:13 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 23:09:36 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 23:00:40 | Nakkala (Kumbukkan Oya) | 1.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 23:02:46 | Moragaswewa (Deduru Oya) | 2.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 23:00:30 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:03:06 | Yaka Wewa (Ma Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:06:00 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:00:05 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:02:20 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:08:50 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:32:33 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 22:01:26 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:05:58 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-04 23:05:41 | Hanwella (Kelani Ganga) | 1.98 | 🟢 Normal | -0.010 |  |
| 2026-12-04 23:04:00 | Badalgama (Maha Oya) | 2.87 | 🟢 Normal | -0.010 |  |
| 2026-12-04 22:02:39 | Rathnapura (Kalu Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2026-12-04 23:02:57 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | -0.010 |  |
| 2026-12-04 23:10:44 | Dunamale (Aththanagalu Oya) | 2.28 | 🟢 Normal | -0.018 |  |
| 2026-12-04 23:09:30 | Giriulla (Maha Oya) | 1.56 | 🟢 Normal | -0.020 |  |
| 2026-12-04 23:00:52 | Horowpothana (Yan Oya) | 3.59 | 🟢 Normal | -0.021 |  |
| 2026-12-04 23:04:27 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-12-04 23:09:02 | Pitabeddara (Nilwala Ganga) | 1.70 | 🟢 Normal | -0.048 |  |
| 2026-12-04 23:03:42 | Thaldena (Mahaweli Ganga) | 1.30 | 🟢 Normal | -0.071 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)