# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_11:38:32-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,785 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🔴 Padiyathalawa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thanthirimale — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 11:38:32 | Galgamuwa (Mee Oya) | 5.77 | 🟡 Alert | -0.018 |  |
| 2026-12-09 11:19:05 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.012 |  |
| 2026-12-09 11:13:02 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.036 |  |
| 2026-12-09 11:12:34 | Thalgahagoda (Nilwala Ganga) | 1.64 | 🟡 Alert | -0.011 |  |
| 2026-12-09 11:09:58 | Badalgama (Maha Oya) | 4.57 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:09:02 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-09 11:08:18 | Peradeniya (Mahaweli Ganga) | 4.10 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-09 11:06:34 | Nakkala (Kumbukkan Oya) | 3.04 | 🟢 Normal | -0.028 |  |
| 2026-12-09 11:06:26 | Horowpothana (Yan Oya) | 7.35 | 🟡 Alert | 0.040 | 🔺 Rising |
| 2026-12-09 11:05:56 | Glencourse (Kelani Ganga) | 11.02 | 🟢 Normal | -0.030 |  |
| 2026-12-09 11:05:52 | Badalgama (Maha Oya) | 4.57 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:05:16 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.019 |  |
| 2026-12-09 11:05:10 | Moragaswewa (Deduru Oya) | 8.00 | 🔴 Major Flood | 0.022 | 🔺 Rising |
| 2026-12-09 11:05:03 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | -0.030 |  |
| 2026-12-09 11:04:20 | Giriulla (Maha Oya) | 3.79 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:04:05 | Panadugama (Nilwala Ganga) | 4.65 | 🟢 Normal | -0.020 |  |
| 2026-12-09 11:04:05 | Katharagama (Menik Ganga) | 1.61 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-09 11:03:49 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.011 |  |
| 2026-12-09 11:03:32 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | -0.010 |  |
| 2026-12-09 11:03:21 | Nawalapitiya (Mahaweli Ganga) | 1.59 | 🟢 Normal | -0.020 |  |
| 2026-12-09 11:03:20 | Hanwella (Kelani Ganga) | 2.94 | 🟢 Normal | -0.030 |  |
| 2026-12-09 11:03:10 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | -0.035 |  |
| 2026-12-09 11:03:03 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.011 |  |
| 2026-12-09 11:03:03 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | -0.021 |  |
| 2026-12-09 11:02:37 | Thanamalwila (Kirindi Oya) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-09 11:02:35 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | -0.060 |  |
| 2026-12-09 11:02:21 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:02:18 | Siyambalanduwa (Heda Oya) | 2.50 | 🟢 Normal | -0.077 |  |
| 2026-12-09 11:02:15 | Weraganthota (Mahaweli Ganga) | 4.80 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-09 11:02:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.33 | 🟢 Normal | -0.121 |  |
| 2026-12-09 11:01:44 | Manampitiya (Mahaweli Ganga) | 5.55 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 11:01:43 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.040 |  |
| 2026-12-09 11:01:34 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:01:24 | Dunamale (Aththanagalu Oya) | 2.60 | 🟢 Normal | -0.021 |  |
| 2026-12-09 11:01:15 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.020 |  |
| 2026-12-09 11:00:57 | Thanthirimale (Malwathu Oya) | 5.00 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-09 11:00:50 | Thaldena (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-09 11:00:33 | Padiyathalawa (Maduru Oya) | 6.82 | 🔴 Major Flood | -0.031 |  |
| 2026-12-09 11:00:22 | Holombuwa (Kelani Ganga) | 1.54 | 🟢 Normal | -0.034 |  |
| 2026-12-09 11:00:10 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | 0.048 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 11:05:10 | Moragaswewa (Deduru Oya) | 8.00 | 🔴 Major Flood | 0.022 | 🔺 Rising |
| 2026-12-09 11:00:33 | Padiyathalawa (Maduru Oya) | 6.82 | 🔴 Major Flood | -0.031 |  |
| 2026-12-09 11:01:44 | Manampitiya (Mahaweli Ganga) | 5.55 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 11:06:26 | Horowpothana (Yan Oya) | 7.35 | 🟡 Alert | 0.040 | 🔺 Rising |
| 2026-12-09 11:00:57 | Thanthirimale (Malwathu Oya) | 5.00 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-09 11:12:34 | Thalgahagoda (Nilwala Ganga) | 1.64 | 🟡 Alert | -0.011 |  |
| 2026-12-09 11:38:32 | Galgamuwa (Mee Oya) | 5.77 | 🟡 Alert | -0.018 |  |
| 2026-12-09 11:02:15 | Weraganthota (Mahaweli Ganga) | 4.80 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-09 11:04:05 | Katharagama (Menik Ganga) | 1.61 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-09 11:00:50 | Thaldena (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-09 11:08:18 | Peradeniya (Mahaweli Ganga) | 4.10 | 🟢 Normal | 0.096 | 🔺 Rising |
| 2026-12-09 11:00:10 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-09 11:04:20 | Giriulla (Maha Oya) | 3.79 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:02:21 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:09:58 | Badalgama (Maha Oya) | 4.57 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:01:34 | Kuda Oya (Kirindi Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-09 11:09:02 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-09 11:03:32 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | -0.010 |  |
| 2026-12-09 11:03:49 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.011 |  |
| 2026-12-09 11:03:03 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.011 |  |
| 2026-12-09 11:19:05 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.012 |  |
| 2026-12-09 11:05:16 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.019 |  |
| 2026-12-09 11:03:21 | Nawalapitiya (Mahaweli Ganga) | 1.59 | 🟢 Normal | -0.020 |  |
| 2026-12-09 11:04:05 | Panadugama (Nilwala Ganga) | 4.65 | 🟢 Normal | -0.020 |  |
| 2026-12-09 11:01:15 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.020 |  |
| 2026-12-09 11:03:03 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | -0.021 |  |
| 2026-12-09 11:02:37 | Thanamalwila (Kirindi Oya) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-09 11:01:24 | Dunamale (Aththanagalu Oya) | 2.60 | 🟢 Normal | -0.021 |  |
| 2026-12-09 11:06:34 | Nakkala (Kumbukkan Oya) | 3.04 | 🟢 Normal | -0.028 |  |
| 2026-12-09 11:03:20 | Hanwella (Kelani Ganga) | 2.94 | 🟢 Normal | -0.030 |  |
| 2026-12-09 11:05:56 | Glencourse (Kelani Ganga) | 11.02 | 🟢 Normal | -0.030 |  |
| 2026-12-09 11:05:03 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | -0.030 |  |
| 2026-12-09 11:00:22 | Holombuwa (Kelani Ganga) | 1.54 | 🟢 Normal | -0.034 |  |
| 2026-12-09 11:03:10 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | -0.035 |  |
| 2026-12-09 11:13:02 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.036 |  |
| 2026-12-09 11:01:43 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.040 |  |
| 2026-12-09 11:02:35 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | -0.060 |  |
| 2026-12-09 11:02:18 | Siyambalanduwa (Heda Oya) | 2.50 | 🟢 Normal | -0.077 |  |
| 2026-12-09 11:02:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.33 | 🟢 Normal | -0.121 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)