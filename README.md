# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_08:32:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,665 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Padiyathalawa — Major Flood; 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Galgamuwa — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 08:32:31 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.008 |  |
| 2026-12-09 08:30:12 | Panadugama (Nilwala Ganga) | 4.72 | 🟢 Normal | -7.510 |  |
| 2026-12-09 08:27:41 | Thalgahagoda (Nilwala Ganga) | 1.67 | 🟡 Alert | -0.021 |  |
| 2026-12-09 08:15:38 | Pitabeddara (Nilwala Ganga) | 1.55 | 🟢 Normal | -0.008 |  |
| 2026-12-09 08:09:25 | Thanthirimale (Malwathu Oya) | 4.95 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-09 08:09:02 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-09 08:08:17 | Galgamuwa (Mee Oya) | 5.83 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-09 08:07:50 | Dunamale (Aththanagalu Oya) | 2.68 | 🟢 Normal | -0.021 |  |
| 2026-12-09 08:07:31 | Rathnapura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.048 |  |
| 2026-12-09 08:07:20 | Katharagama (Menik Ganga) | 1.60 | 🟢 Normal | -0.101 |  |
| 2026-12-09 08:06:14 | Panadugama (Nilwala Ganga) | 7.72 | 🔴 Major Flood | -7.510 |  |
| 2026-12-09 08:06:12 | Thaldena (Mahaweli Ganga) | 1.97 | 🟢 Normal | -0.077 |  |
| 2026-12-09 08:05:58 | Badalgama (Maha Oya) | 4.73 | 🟢 Normal | -0.060 |  |
| 2026-12-09 08:05:36 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-09 08:04:48 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | -0.019 |  |
| 2026-12-09 08:04:28 | Weraganthota (Mahaweli Ganga) | 4.88 | 🟢 Normal | 0.425 | 🔺 Rising |
| 2026-12-09 08:04:23 | Hanwella (Kelani Ganga) | 3.03 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-09 08:04:22 | Glencourse (Kelani Ganga) | 11.18 | 🟢 Normal | -0.063 |  |
| 2026-12-09 08:04:16 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 08:04:01 | Holombuwa (Kelani Ganga) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-09 08:03:50 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:03:41 | Padiyathalawa (Maduru Oya) | 7.45 | 🔴 Major Flood | 3.668 | 🔺 Rising |
| 2026-12-09 08:03:38 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | -0.204 |  |
| 2026-12-09 08:03:18 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:03:17 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:03:08 | Thanamalwila (Kirindi Oya) | 1.84 | 🟢 Normal | -0.041 |  |
| 2026-12-09 08:03:05 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.101 |  |
| 2026-12-09 08:02:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.75 | 🟢 Normal | -0.100 |  |
| 2026-12-09 08:02:37 | Giriulla (Maha Oya) | 3.84 | 🟢 Normal | -0.030 |  |
| 2026-12-09 08:02:31 | Wellawaya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.061 |  |
| 2026-12-09 08:02:30 | Horowpothana (Yan Oya) | 7.25 | 🟡 Alert | 0.033 | 🔺 Rising |
| 2026-12-09 08:02:17 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 08:02:13 | Moraketiya (Walawe Ganga) | 2.68 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-09 08:02:10 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-09 08:02:05 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.060 |  |
| 2026-12-09 08:01:49 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:01:46 | Manampitiya (Mahaweli Ganga) | 5.51 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 08:01:14 | Moragaswewa (Deduru Oya) | 7.90 | 🔴 Major Flood | 0.050 | 🔺 Rising |
| 2026-12-09 08:00:39 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:00:11 | Siyambalanduwa (Heda Oya) | 2.46 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 08:03:41 | Padiyathalawa (Maduru Oya) | 7.45 | 🔴 Major Flood | 3.668 | 🔺 Rising |
| 2026-12-09 08:01:14 | Moragaswewa (Deduru Oya) | 7.90 | 🔴 Major Flood | 0.050 | 🔺 Rising |
| 2026-12-09 08:01:46 | Manampitiya (Mahaweli Ganga) | 5.51 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 08:02:30 | Horowpothana (Yan Oya) | 7.25 | 🟡 Alert | 0.033 | 🔺 Rising |
| 2026-12-09 08:08:17 | Galgamuwa (Mee Oya) | 5.83 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-09 08:27:41 | Thalgahagoda (Nilwala Ganga) | 1.67 | 🟡 Alert | -0.021 |  |
| 2026-12-09 08:04:28 | Weraganthota (Mahaweli Ganga) | 4.88 | 🟢 Normal | 0.425 | 🔺 Rising |
| 2026-12-09 08:02:13 | Moraketiya (Walawe Ganga) | 2.68 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-09 08:09:25 | Thanthirimale (Malwathu Oya) | 4.95 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-09 08:02:17 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 08:04:23 | Hanwella (Kelani Ganga) | 3.03 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-09 08:00:11 | Siyambalanduwa (Heda Oya) | 2.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 08:04:16 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 08:03:50 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:00:39 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:01:49 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:03:18 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:32:31 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.008 |  |
| 2026-12-09 08:15:38 | Pitabeddara (Nilwala Ganga) | 1.55 | 🟢 Normal | -0.008 |  |
| 2026-12-09 08:09:02 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-09 08:04:01 | Holombuwa (Kelani Ganga) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-09 08:05:36 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-09 08:04:48 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | -0.019 |  |
| 2026-12-09 08:02:10 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-09 08:07:50 | Dunamale (Aththanagalu Oya) | 2.68 | 🟢 Normal | -0.021 |  |
| 2026-12-09 08:02:37 | Giriulla (Maha Oya) | 3.84 | 🟢 Normal | -0.030 |  |
| 2026-12-09 08:03:08 | Thanamalwila (Kirindi Oya) | 1.84 | 🟢 Normal | -0.041 |  |
| 2026-12-09 08:07:31 | Rathnapura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.048 |  |
| 2026-12-09 08:02:05 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.060 |  |
| 2026-12-09 08:05:58 | Badalgama (Maha Oya) | 4.73 | 🟢 Normal | -0.060 |  |
| 2026-12-09 08:02:31 | Wellawaya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.061 |  |
| 2026-12-09 08:04:22 | Glencourse (Kelani Ganga) | 11.18 | 🟢 Normal | -0.063 |  |
| 2026-12-09 07:05:19 | Nakkala (Kumbukkan Oya) | 3.60 | 🟢 Normal | -0.076 |  |
| 2026-12-09 08:06:12 | Thaldena (Mahaweli Ganga) | 1.97 | 🟢 Normal | -0.077 |  |
| 2026-12-09 08:02:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.75 | 🟢 Normal | -0.100 |  |
| 2026-12-09 08:03:05 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.101 |  |
| 2026-12-09 08:07:20 | Katharagama (Menik Ganga) | 1.60 | 🟢 Normal | -0.101 |  |
| 2026-12-09 08:03:38 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | -0.204 |  |
| 2026-12-09 08:30:12 | Panadugama (Nilwala Ganga) | 4.72 | 🟢 Normal | -7.510 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)