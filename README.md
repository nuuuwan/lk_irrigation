# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_17:23:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,018 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 17:23:43 | Giriulla (Maha Oya) | 3.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:17:00 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:12:53 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 17:12:43 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:11:52 | Dunamale (Aththanagalu Oya) | 2.46 | 🟢 Normal | -0.036 |  |
| 2026-12-09 17:08:38 | Moraketiya (Walawe Ganga) | 2.68 | 🟢 Normal | -0.018 |  |
| 2026-12-09 17:08:13 | Peradeniya (Mahaweli Ganga) | 3.93 | 🟢 Normal | -0.022 |  |
| 2026-12-09 17:07:44 | Glencourse (Kelani Ganga) | 10.76 | 🟢 Normal | -48.000 |  |
| 2026-12-09 17:07:41 | Glencourse (Kelani Ganga) | 10.80 | 🟢 Normal | -48.000 |  |
| 2026-12-09 17:07:39 | Weraganthota (Mahaweli Ganga) | 4.20 | 🟢 Normal | -0.443 |  |
| 2026-12-09 17:07:36 | Manampitiya (Mahaweli Ganga) | 5.70 | 🟠 Minor Flood | 0.018 | 🔺 Rising |
| 2026-12-09 17:07:26 | Moragaswewa (Deduru Oya) | 7.10 | 🔴 Major Flood | 0.000 |  |
| 2026-12-09 17:06:55 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-09 17:06:34 | Holombuwa (Kelani Ganga) | 1.56 | 🟢 Normal | -0.058 |  |
| 2026-12-09 17:05:17 | Katharagama (Menik Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:04:40 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-09 17:04:30 | Ellagawa (Kalu Ganga) | 5.48 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:04:29 | Panadugama (Nilwala Ganga) | 4.40 | 🟢 Normal | -0.051 |  |
| 2026-12-09 17:04:27 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2026-12-09 17:04:11 | Badalgama (Maha Oya) | 4.45 | 🟢 Normal | -0.011 |  |
| 2026-12-09 17:03:54 | Kuda Oya (Kirindi Oya) | 1.86 | 🟢 Normal | -0.038 |  |
| 2026-12-09 17:03:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 17:03:13 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.040 |  |
| 2026-12-09 17:03:10 | Siyambalanduwa (Heda Oya) | 2.91 | 🟢 Normal | -0.050 |  |
| 2026-12-09 17:03:02 | Nakkala (Kumbukkan Oya) | 3.52 | 🟢 Normal | -0.172 |  |
| 2026-12-09 17:02:57 | Wellawaya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 17:02:44 | Thaldena (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-09 17:02:41 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-09 17:02:19 | Pitabeddara (Nilwala Ganga) | 1.39 | 🟢 Normal | -0.021 |  |
| 2026-12-09 17:02:09 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | -0.071 |  |
| 2026-12-09 17:02:06 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-09 17:01:58 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-09 17:01:43 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:01:41 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | -0.090 |  |
| 2026-12-09 17:01:40 | Thanthirimale (Malwathu Oya) | 5.24 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-09 17:01:31 | Galgamuwa (Mee Oya) | 5.30 | 🟡 Alert | -0.107 |  |
| 2026-12-09 17:01:23 | Thanamalwila (Kirindi Oya) | 1.74 | 🟢 Normal | -0.021 |  |
| 2026-12-09 17:01:12 | Horowpothana (Yan Oya) | 7.48 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-09 17:00:58 | Padiyathalawa (Maduru Oya) | 3.30 | 🟢 Normal | -0.933 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 17:07:26 | Moragaswewa (Deduru Oya) | 7.10 | 🔴 Major Flood | 0.000 |  |
| 2026-12-09 17:07:36 | Manampitiya (Mahaweli Ganga) | 5.70 | 🟠 Minor Flood | 0.018 | 🔺 Rising |
| 2026-12-09 17:01:40 | Thanthirimale (Malwathu Oya) | 5.24 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-09 17:01:12 | Horowpothana (Yan Oya) | 7.48 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-09 17:12:53 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 17:01:31 | Galgamuwa (Mee Oya) | 5.30 | 🟡 Alert | -0.107 |  |
| 2026-12-09 17:04:27 | Rathnapura (Kalu Ganga) | 2.15 | 🟢 Normal | 0.129 | 🔺 Rising |
| 2026-12-09 17:01:58 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-09 17:02:06 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-09 17:02:44 | Thaldena (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-09 17:03:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 17:02:57 | Wellawaya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 15:20:29 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-09 17:01:43 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:23:43 | Giriulla (Maha Oya) | 3.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:02:41 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:04:30 | Ellagawa (Kalu Ganga) | 5.48 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:05:17 | Katharagama (Menik Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:17:00 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-09 17:06:55 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-09 17:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-12-09 17:04:40 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-09 17:04:11 | Badalgama (Maha Oya) | 4.45 | 🟢 Normal | -0.011 |  |
| 2026-12-09 17:08:38 | Moraketiya (Walawe Ganga) | 2.68 | 🟢 Normal | -0.018 |  |
| 2026-12-09 17:02:19 | Pitabeddara (Nilwala Ganga) | 1.39 | 🟢 Normal | -0.021 |  |
| 2026-12-09 17:01:23 | Thanamalwila (Kirindi Oya) | 1.74 | 🟢 Normal | -0.021 |  |
| 2026-12-09 17:08:13 | Peradeniya (Mahaweli Ganga) | 3.93 | 🟢 Normal | -0.022 |  |
| 2026-12-09 17:11:52 | Dunamale (Aththanagalu Oya) | 2.46 | 🟢 Normal | -0.036 |  |
| 2026-12-09 17:03:54 | Kuda Oya (Kirindi Oya) | 1.86 | 🟢 Normal | -0.038 |  |
| 2026-12-09 17:03:13 | Hanwella (Kelani Ganga) | 2.71 | 🟢 Normal | -0.040 |  |
| 2026-12-09 17:03:10 | Siyambalanduwa (Heda Oya) | 2.91 | 🟢 Normal | -0.050 |  |
| 2026-12-09 17:04:29 | Panadugama (Nilwala Ganga) | 4.40 | 🟢 Normal | -0.051 |  |
| 2026-12-09 17:06:34 | Holombuwa (Kelani Ganga) | 1.56 | 🟢 Normal | -0.058 |  |
| 2026-12-09 17:02:09 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | -0.071 |  |
| 2026-12-09 17:01:41 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | -0.090 |  |
| 2026-12-09 17:03:02 | Nakkala (Kumbukkan Oya) | 3.52 | 🟢 Normal | -0.172 |  |
| 2026-12-09 17:07:39 | Weraganthota (Mahaweli Ganga) | 4.20 | 🟢 Normal | -0.443 |  |
| 2026-12-09 17:00:58 | Padiyathalawa (Maduru Oya) | 3.30 | 🟢 Normal | -0.933 |  |
| 2026-12-09 17:07:44 | Glencourse (Kelani Ganga) | 10.76 | 🟢 Normal | -48.000 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)