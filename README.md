# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_15:20:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,941 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟠 Padiyathalawa — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thanthirimale — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 15:20:29 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-09 15:13:50 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.013 |  |
| 2026-12-09 15:13:38 | Moragaswewa (Deduru Oya) | 7.80 | 🔴 Major Flood | -0.135 |  |
| 2026-12-09 15:10:22 | Galgamuwa (Mee Oya) | 5.50 | 🟡 Alert | -0.109 |  |
| 2026-12-09 15:09:47 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:08:13 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-09 15:07:13 | Katharagama (Menik Ganga) | 1.94 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-09 15:06:15 | Thalgahagoda (Nilwala Ganga) | 1.60 | 🟡 Alert | -0.011 |  |
| 2026-12-09 15:05:56 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | -0.020 |  |
| 2026-12-09 15:05:38 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-09 15:04:37 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-09 15:04:27 | Glencourse (Kelani Ganga) | 10.86 | 🟢 Normal | -0.068 |  |
| 2026-12-09 15:04:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.020 |  |
| 2026-12-09 15:04:15 | Holombuwa (Kelani Ganga) | 1.65 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 15:04:05 | Padiyathalawa (Maduru Oya) | 4.90 | 🟠 Minor Flood | -0.653 |  |
| 2026-12-09 15:03:55 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:03:52 | Dunamale (Aththanagalu Oya) | 2.52 | 🟢 Normal | -0.021 |  |
| 2026-12-09 15:03:48 | Panadugama (Nilwala Ganga) | 4.49 | 🟢 Normal | -0.042 |  |
| 2026-12-09 15:03:47 | Giriulla (Maha Oya) | 3.72 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:03:34 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-09 15:03:31 | Thanamalwila (Kirindi Oya) | 1.78 | 🟢 Normal | -0.042 |  |
| 2026-12-09 15:02:55 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-09 15:02:38 | Pitabeddara (Nilwala Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-09 15:02:28 | Hanwella (Kelani Ganga) | 2.77 | 🟢 Normal | -0.040 |  |
| 2026-12-09 15:02:16 | Badalgama (Maha Oya) | 4.47 | 🟢 Normal | -0.010 |  |
| 2026-12-09 15:02:09 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 15:02:04 | Weraganthota (Mahaweli Ganga) | 4.80 | 🟢 Normal | -0.092 |  |
| 2026-12-09 15:01:59 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-09 15:01:56 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:01:50 | Giriulla (Maha Oya) | 3.72 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:01:31 | Siyambalanduwa (Heda Oya) | 3.00 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-09 15:01:30 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:01:29 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:01:23 | Thaldena (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 15:01:16 | Nakkala (Kumbukkan Oya) | 3.78 | 🟢 Normal | -0.021 |  |
| 2026-12-09 15:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-09 15:01:09 | Thanthirimale (Malwathu Oya) | 5.19 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-09 15:01:06 | Manampitiya (Mahaweli Ganga) | 5.65 | 🟠 Minor Flood | 0.020 | 🔺 Rising |
| 2026-12-09 15:00:51 | Kuda Oya (Kirindi Oya) | 1.90 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 15:13:38 | Moragaswewa (Deduru Oya) | 7.80 | 🔴 Major Flood | -0.135 |  |
| 2026-12-09 15:01:06 | Manampitiya (Mahaweli Ganga) | 5.65 | 🟠 Minor Flood | 0.020 | 🔺 Rising |
| 2026-12-09 15:04:05 | Padiyathalawa (Maduru Oya) | 4.90 | 🟠 Minor Flood | -0.653 |  |
| 2026-12-09 14:05:47 | Horowpothana (Yan Oya) | 7.43 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-09 15:01:09 | Thanthirimale (Malwathu Oya) | 5.19 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-09 15:06:15 | Thalgahagoda (Nilwala Ganga) | 1.60 | 🟡 Alert | -0.011 |  |
| 2026-12-09 15:10:22 | Galgamuwa (Mee Oya) | 5.50 | 🟡 Alert | -0.109 |  |
| 2026-12-09 15:01:59 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-09 15:07:13 | Katharagama (Menik Ganga) | 1.94 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2026-12-09 15:02:09 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 15:01:23 | Thaldena (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 15:02:55 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-09 15:01:31 | Siyambalanduwa (Heda Oya) | 3.00 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-09 15:04:37 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-09 15:04:15 | Holombuwa (Kelani Ganga) | 1.65 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-09 15:03:34 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-09 15:20:29 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-09 15:01:29 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:01:30 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:03:47 | Giriulla (Maha Oya) | 3.72 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:03:55 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:01:56 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:09:47 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 15:08:13 | Baddegama (Gin Ganga) | 1.57 | 🟢 Normal | -0.009 |  |
| 2026-12-09 15:05:38 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-09 15:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-09 15:00:51 | Kuda Oya (Kirindi Oya) | 1.90 | 🟢 Normal | -0.010 |  |
| 2026-12-09 15:02:16 | Badalgama (Maha Oya) | 4.47 | 🟢 Normal | -0.010 |  |
| 2026-12-09 15:13:50 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.013 |  |
| 2026-12-09 15:05:56 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | -0.020 |  |
| 2026-12-09 15:02:38 | Pitabeddara (Nilwala Ganga) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-12-09 15:04:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.020 |  |
| 2026-12-09 15:01:16 | Nakkala (Kumbukkan Oya) | 3.78 | 🟢 Normal | -0.021 |  |
| 2026-12-09 15:03:52 | Dunamale (Aththanagalu Oya) | 2.52 | 🟢 Normal | -0.021 |  |
| 2026-12-09 15:02:28 | Hanwella (Kelani Ganga) | 2.77 | 🟢 Normal | -0.040 |  |
| 2026-12-09 15:03:48 | Panadugama (Nilwala Ganga) | 4.49 | 🟢 Normal | -0.042 |  |
| 2026-12-09 15:03:31 | Thanamalwila (Kirindi Oya) | 1.78 | 🟢 Normal | -0.042 |  |
| 2026-12-09 15:04:27 | Glencourse (Kelani Ganga) | 10.86 | 🟢 Normal | -0.068 |  |
| 2026-12-09 15:02:04 | Weraganthota (Mahaweli Ganga) | 4.80 | 🟢 Normal | -0.092 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)