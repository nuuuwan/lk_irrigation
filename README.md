# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_09:09:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,701 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🔴 Padiyathalawa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Galgamuwa — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 09:09:54 | Horowpothana (Yan Oya) | 7.28 | 🟡 Alert | 0.027 | 🔺 Rising |
| 2026-12-09 09:09:04 | Galgamuwa (Mee Oya) | 5.83 | 🟡 Alert | 0.000 |  |
| 2026-12-09 09:08:41 | Thanthirimale (Malwathu Oya) | 4.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 09:07:47 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:07:24 | Thanamalwila (Kirindi Oya) | 1.82 | 🟢 Normal | -0.019 |  |
| 2026-12-09 09:07:05 | Moragaswewa (Deduru Oya) | 7.94 | 🔴 Major Flood | 0.036 | 🔺 Rising |
| 2026-12-09 09:06:18 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | -0.059 |  |
| 2026-12-09 09:05:47 | Katharagama (Menik Ganga) | 1.52 | 🟢 Normal | -0.082 |  |
| 2026-12-09 09:05:38 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-09 09:05:29 | Badalgama (Maha Oya) | 4.70 | 🟢 Normal | -0.030 |  |
| 2026-12-09 09:05:10 | Weraganthota (Mahaweli Ganga) | 4.31 | 🟢 Normal | -0.563 |  |
| 2026-12-09 09:04:39 | Panadugama (Nilwala Ganga) | 4.69 | 🟢 Normal | -0.052 |  |
| 2026-12-09 09:04:30 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | -0.050 |  |
| 2026-12-09 09:04:25 | Moraketiya (Walawe Ganga) | 2.73 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-09 09:03:51 | Holombuwa (Kelani Ganga) | 1.62 | 🟢 Normal | -0.020 |  |
| 2026-12-09 09:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | -0.148 |  |
| 2026-12-09 09:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.64 | 🟢 Normal | -0.019 |  |
| 2026-12-09 09:03:32 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:03:04 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | -0.080 |  |
| 2026-12-09 09:02:52 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:02:27 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:02:17 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-09 09:02:17 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | -0.083 |  |
| 2026-12-09 09:02:17 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 09:02:00 | Giriulla (Maha Oya) | 3.81 | 🟢 Normal | -0.030 |  |
| 2026-12-09 09:01:57 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:01:54 | Manampitiya (Mahaweli Ganga) | 5.52 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 09:01:48 | Siyambalanduwa (Heda Oya) | 2.54 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-09 09:01:32 | Wellawaya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.061 |  |
| 2026-12-09 09:01:21 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:01:14 | Peradeniya (Mahaweli Ganga) | 4.05 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-09 09:01:11 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.188 |  |
| 2026-12-09 09:01:10 | Thalgahagoda (Nilwala Ganga) | 1.65 | 🟡 Alert | -0.036 |  |
| 2026-12-09 09:00:40 | Nakkala (Kumbukkan Oya) | 3.22 | 🟢 Normal | -0.198 |  |
| 2026-12-09 09:00:38 | Padiyathalawa (Maduru Oya) | 6.70 | 🔴 Major Flood | -0.790 |  |
| 2026-12-09 09:00:33 | Nagalagam Street (Kelani Ganga) | 0.29 | 🟢 Normal | -0.016 |  |
| 2026-12-09 08:32:31 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.008 |  |
| 2026-12-09 08:30:12 | Panadugama (Nilwala Ganga) | 4.72 | 🟢 Normal | -0.052 |  |
| 2026-12-09 08:27:41 | Thalgahagoda (Nilwala Ganga) | 1.67 | 🟡 Alert | -0.036 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 09:07:05 | Moragaswewa (Deduru Oya) | 7.94 | 🔴 Major Flood | 0.036 | 🔺 Rising |
| 2026-12-09 09:00:38 | Padiyathalawa (Maduru Oya) | 6.70 | 🔴 Major Flood | -0.790 |  |
| 2026-12-09 09:01:54 | Manampitiya (Mahaweli Ganga) | 5.52 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 09:09:54 | Horowpothana (Yan Oya) | 7.28 | 🟡 Alert | 0.027 | 🔺 Rising |
| 2026-12-09 09:09:04 | Galgamuwa (Mee Oya) | 5.83 | 🟡 Alert | 0.000 |  |
| 2026-12-09 09:01:10 | Thalgahagoda (Nilwala Ganga) | 1.65 | 🟡 Alert | -0.036 |  |
| 2026-12-09 09:05:38 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-09 09:01:48 | Siyambalanduwa (Heda Oya) | 2.54 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-09 09:02:17 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-09 09:01:14 | Peradeniya (Mahaweli Ganga) | 4.05 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-09 09:04:25 | Moraketiya (Walawe Ganga) | 2.73 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-09 09:02:17 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 09:08:41 | Thanthirimale (Malwathu Oya) | 4.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 09:02:52 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:07:47 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:01:57 | Norwood (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:02:27 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:03:18 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-09 09:03:32 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 08:32:31 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.008 |  |
| 2026-12-09 09:00:33 | Nagalagam Street (Kelani Ganga) | 0.29 | 🟢 Normal | -0.016 |  |
| 2026-12-09 09:07:24 | Thanamalwila (Kirindi Oya) | 1.82 | 🟢 Normal | -0.019 |  |
| 2026-12-09 09:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.64 | 🟢 Normal | -0.019 |  |
| 2026-12-09 09:03:51 | Holombuwa (Kelani Ganga) | 1.62 | 🟢 Normal | -0.020 |  |
| 2026-12-09 08:07:50 | Dunamale (Aththanagalu Oya) | 2.68 | 🟢 Normal | -0.021 |  |
| 2026-12-09 09:05:29 | Badalgama (Maha Oya) | 4.70 | 🟢 Normal | -0.030 |  |
| 2026-12-09 09:02:00 | Giriulla (Maha Oya) | 3.81 | 🟢 Normal | -0.030 |  |
| 2026-12-09 08:07:31 | Rathnapura (Kalu Ganga) | 2.10 | 🟢 Normal | -0.048 |  |
| 2026-12-09 09:04:30 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | -0.050 |  |
| 2026-12-09 09:04:39 | Panadugama (Nilwala Ganga) | 4.69 | 🟢 Normal | -0.052 |  |
| 2026-12-09 09:06:18 | Baddegama (Gin Ganga) | 1.68 | 🟢 Normal | -0.059 |  |
| 2026-12-09 09:01:32 | Wellawaya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.061 |  |
| 2026-12-09 09:03:04 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | -0.080 |  |
| 2026-12-09 09:05:47 | Katharagama (Menik Ganga) | 1.52 | 🟢 Normal | -0.082 |  |
| 2026-12-09 09:02:17 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | -0.083 |  |
| 2026-12-09 09:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.60 | 🟢 Normal | -0.148 |  |
| 2026-12-09 09:01:11 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.188 |  |
| 2026-12-09 09:00:40 | Nakkala (Kumbukkan Oya) | 3.22 | 🟢 Normal | -0.198 |  |
| 2026-12-09 09:05:10 | Weraganthota (Mahaweli Ganga) | 4.31 | 🟢 Normal | -0.563 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)