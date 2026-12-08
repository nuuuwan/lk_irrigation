# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_19:19:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,196 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Moragaswewa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Galgamuwa — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **14** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 19:19:52 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 19:16:18 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-08 19:15:03 | Thaldena (Mahaweli Ganga) | 2.55 | 🟢 Normal | -0.009 |  |
| 2026-12-08 19:11:47 | Badalgama (Maha Oya) | 3.82 | 🟢 Normal | 0.000 |  |
| 2026-12-08 19:11:17 | Horowpothana (Yan Oya) | 7.15 | 🟡 Alert | 0.000 |  |
| 2026-12-08 19:10:59 | Panadugama (Nilwala Ganga) | 5.03 | 🟡 Alert | -0.019 |  |
| 2026-12-08 19:08:25 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.032 |  |
| 2026-12-08 19:08:09 | Manampitiya (Mahaweli Ganga) | 5.38 | 🟠 Minor Flood | 0.029 | 🔺 Rising |
| 2026-12-08 19:07:58 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | -0.027 |  |
| 2026-12-08 19:07:49 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 19:07:11 | Pitabeddara (Nilwala Ganga) | 1.67 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 19:06:51 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | -0.036 |  |
| 2026-12-08 19:06:35 | Peradeniya (Mahaweli Ganga) | 5.25 | 🟡 Alert | -0.139 |  |
| 2026-12-08 19:06:00 | Katharagama (Menik Ganga) | 1.93 | 🟢 Normal | 0.050 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 19:03:02 | Moragaswewa (Deduru Oya) | 6.45 | 🟠 Minor Flood | 0.070 | 🔺 Rising |
| 2026-12-08 19:08:09 | Manampitiya (Mahaweli Ganga) | 5.38 | 🟠 Minor Flood | 0.029 | 🔺 Rising |
| 2026-12-08 19:19:52 | Thalgahagoda (Nilwala Ganga) | 1.74 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 18:05:25 | Galgamuwa (Mee Oya) | 4.87 | 🟡 Alert | 0.072 | 🔺 Rising |
| 2026-12-08 19:11:17 | Horowpothana (Yan Oya) | 7.15 | 🟡 Alert | 0.000 |  |
| 2026-12-08 19:10:59 | Panadugama (Nilwala Ganga) | 5.03 | 🟡 Alert | -0.019 |  |
| 2026-12-08 19:06:35 | Peradeniya (Mahaweli Ganga) | 5.25 | 🟡 Alert | -0.139 |  |
| 2026-12-08 18:06:57 | Weraganthota (Mahaweli Ganga) | 4.49 | 🟢 Normal | 1.015 | 🔺 Rising |
| 2026-12-08 19:01:46 | Nakkala (Kumbukkan Oya) | 4.25 | 🟢 Normal | 0.675 | 🔺 Rising |
| 2026-12-08 19:01:20 | Holombuwa (Kelani Ganga) | 2.10 | 🟢 Normal | 0.431 | 🔺 Rising |
| 2026-12-08 19:00:10 | Wellawaya (Kirindi Oya) | 2.00 | 🟢 Normal | 0.321 | 🔺 Rising |
| 2026-12-08 19:03:52 | Siyambalanduwa (Heda Oya) | 3.12 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-08 19:04:29 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | 0.098 | 🔺 Rising |
| 2026-12-08 19:04:28 | Glencourse (Kelani Ganga) | 10.55 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-08 19:05:24 | Deraniyagala (Kelani Ganga) | 0.89 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-08 18:00:11 | Thanthirimale (Malwathu Oya) | 4.11 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-08 19:02:42 | Giriulla (Maha Oya) | 3.08 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-08 19:01:29 | Kuda Oya (Kirindi Oya) | 2.05 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-08 19:06:00 | Katharagama (Menik Ganga) | 1.93 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-08 19:02:01 | Nawalapitiya (Mahaweli Ganga) | 1.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-08 19:04:36 | Norwood (Kelani Ganga) | 1.17 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 19:02:34 | Thanamalwila (Kirindi Oya) | 1.92 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 19:04:48 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 19:02:53 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 19:07:49 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 19:07:11 | Pitabeddara (Nilwala Ganga) | 1.67 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 19:02:32 | Yaka Wewa (Ma Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-08 19:03:56 | Moraketiya (Walawe Ganga) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-08 19:11:47 | Badalgama (Maha Oya) | 3.82 | 🟢 Normal | 0.000 |  |
| 2026-12-08 19:16:18 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-08 19:15:03 | Thaldena (Mahaweli Ganga) | 2.55 | 🟢 Normal | -0.009 |  |
| 2026-12-08 18:59:44 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.010 |  |
| 2026-12-08 19:02:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.94 | 🟢 Normal | -0.020 |  |
| 2026-12-08 19:04:31 | Hanwella (Kelani Ganga) | 2.34 | 🟢 Normal | -0.021 |  |
| 2026-12-08 19:07:58 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | -0.027 |  |
| 2026-12-08 19:08:25 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.032 |  |
| 2026-12-08 19:06:51 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | -0.036 |  |
| 2026-12-08 19:04:57 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | -0.129 |  |
| 2026-12-08 19:04:30 | Padiyathalawa (Maduru Oya) | 3.75 | 🟢 Normal | -0.339 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)