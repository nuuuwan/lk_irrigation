# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_05:22:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,431 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Moragaswewa — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 05:22:10 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | -0.110 |  |
| 2026-12-10 05:22:05 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.008 |  |
| 2026-12-10 05:19:28 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.043 |  |
| 2026-12-10 05:11:39 | Panadugama (Nilwala Ganga) | 4.14 | 🟢 Normal | -0.016 |  |
| 2026-12-10 05:11:11 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-10 05:10:45 | Baddegama (Gin Ganga) | 1.41 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-10 05:09:44 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 05:07:08 | Badalgama (Maha Oya) | 4.13 | 🟢 Normal | -0.049 |  |
| 2026-12-10 05:06:49 | Moraketiya (Walawe Ganga) | 2.10 | 🟢 Normal | -0.442 |  |
| 2026-12-10 05:06:44 | Siyambalanduwa (Heda Oya) | 1.82 | 🟢 Normal | -0.047 |  |
| 2026-12-10 05:06:42 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | -0.046 |  |
| 2026-12-10 05:06:20 | Thanamalwila (Kirindi Oya) | 1.69 | 🟢 Normal | -0.028 |  |
| 2026-12-10 05:06:17 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | -0.024 |  |
| 2026-12-10 05:06:08 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-10 05:06:06 | Glencourse (Kelani Ganga) | 10.48 | 🟢 Normal | -0.009 |  |
| 2026-12-10 05:05:54 | Magura (Kalu Ganga) | 1.56 | 🟢 Normal | -0.015 |  |
| 2026-12-10 05:05:28 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.080 |  |
| 2026-12-10 05:05:06 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 05:05:06 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 05:04:07 | Thaldena (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.051 |  |
| 2026-12-10 05:04:00 | Giriulla (Maha Oya) | 3.20 | 🟢 Normal | -0.030 |  |
| 2026-12-10 05:03:14 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.186 |  |
| 2026-12-10 05:03:01 | Peradeniya (Mahaweli Ganga) | 3.38 | 🟢 Normal | -0.059 |  |
| 2026-12-10 05:02:57 | Ellagawa (Kalu Ganga) | 5.87 | 🟢 Normal | -0.010 |  |
| 2026-12-10 05:02:55 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-10 05:02:28 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-10 05:02:11 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | -0.042 |  |
| 2026-12-10 05:02:09 | Hanwella (Kelani Ganga) | 2.40 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-10 05:02:07 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.021 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-10 04:03:51 | Moragaswewa (Deduru Oya) | 6.45 | 🟠 Minor Flood | -0.055 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-10 05:06:42 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | -0.046 |  |
| 2026-12-10 05:01:04 | Horowpothana (Yan Oya) | 7.28 | 🟡 Alert | -0.050 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-10 05:06:08 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-10 05:00:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.82 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-10 05:02:09 | Hanwella (Kelani Ganga) | 2.40 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-10 05:10:45 | Baddegama (Gin Ganga) | 1.41 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-10 05:02:07 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-10 05:05:06 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 05:11:11 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-10 05:02:55 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-10 05:09:44 | Katharagama (Menik Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-10 05:05:06 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-10 05:02:28 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-10 05:22:05 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.008 |  |
| 2026-12-10 05:06:06 | Glencourse (Kelani Ganga) | 10.48 | 🟢 Normal | -0.009 |  |
| 2026-12-10 05:02:57 | Ellagawa (Kalu Ganga) | 5.87 | 🟢 Normal | -0.010 |  |
| 2026-12-10 05:05:54 | Magura (Kalu Ganga) | 1.56 | 🟢 Normal | -0.015 |  |
| 2026-12-10 05:11:39 | Panadugama (Nilwala Ganga) | 4.14 | 🟢 Normal | -0.016 |  |
| 2026-12-10 05:01:08 | Kuda Oya (Kirindi Oya) | 1.84 | 🟢 Normal | -0.016 |  |
| 2026-12-10 05:01:05 | Nawalapitiya (Mahaweli Ganga) | 1.43 | 🟢 Normal | -0.021 |  |
| 2026-12-10 05:06:17 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | -0.024 |  |
| 2026-12-10 05:06:20 | Thanamalwila (Kirindi Oya) | 1.69 | 🟢 Normal | -0.028 |  |
| 2026-12-10 05:04:00 | Giriulla (Maha Oya) | 3.20 | 🟢 Normal | -0.030 |  |
| 2026-12-10 05:02:11 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | -0.042 |  |
| 2026-12-10 05:19:28 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.043 |  |
| 2026-12-10 05:06:44 | Siyambalanduwa (Heda Oya) | 1.82 | 🟢 Normal | -0.047 |  |
| 2026-12-10 05:07:08 | Badalgama (Maha Oya) | 4.13 | 🟢 Normal | -0.049 |  |
| 2026-12-10 05:01:00 | Nakkala (Kumbukkan Oya) | 2.30 | 🟢 Normal | -0.050 |  |
| 2026-12-10 05:04:07 | Thaldena (Mahaweli Ganga) | 1.49 | 🟢 Normal | -0.051 |  |
| 2026-12-10 05:03:01 | Peradeniya (Mahaweli Ganga) | 3.38 | 🟢 Normal | -0.059 |  |
| 2026-12-10 05:05:28 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.080 |  |
| 2026-12-10 05:22:10 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | -0.110 |  |
| 2026-12-10 05:03:14 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.186 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |
| 2026-12-10 05:06:49 | Moraketiya (Walawe Ganga) | 2.10 | 🟢 Normal | -0.442 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)