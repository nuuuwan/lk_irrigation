# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_04:02:41-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,689 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 04:02:41 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 04:02:37 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.040 |  |
| 2026-12-07 04:02:21 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-07 04:02:12 | Giriulla (Maha Oya) | 2.00 | 🟢 Normal | -1.166 |  |
| 2026-12-07 04:01:45 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | -0.107 |  |
| 2026-12-07 04:01:43 | Thalgahagoda (Nilwala Ganga) | 1.60 | 🟡 Alert | 0.000 |  |
| 2026-12-07 04:01:41 | Thanamalwila (Kirindi Oya) | 1.18 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 04:01:36 | Moraketiya (Walawe Ganga) | 2.11 | 🟢 Normal | -0.081 |  |
| 2026-12-07 04:01:17 | Holombuwa (Kelani Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-07 04:01:07 | Glencourse (Kelani Ganga) | 10.80 | 🟢 Normal | -0.112 |  |
| 2026-12-07 04:01:05 | Pitabeddara (Nilwala Ganga) | 2.60 | 🟢 Normal | -0.407 |  |
| 2026-12-07 04:01:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.41 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-07 04:00:59 | Moragaswewa (Deduru Oya) | 4.25 | 🟢 Normal | -0.070 |  |
| 2026-12-07 03:58:25 | Magura (Kalu Ganga) | 2.25 | 🟢 Normal | -0.098 |  |
| 2026-12-07 03:46:12 | Magura (Kalu Ganga) | 2.27 | 🟢 Normal | -0.098 |  |
| 2026-12-07 03:37:18 | Magura (Kalu Ganga) | 2.28 | 🟢 Normal | -0.098 |  |
| 2026-12-07 03:35:04 | Urawa (Nilwala Ganga) | 1.82 | 🟢 Normal | -14.400 |  |
| 2026-12-07 03:34:44 | Urawa (Nilwala Ganga) | 1.90 | 🟢 Normal | -14.400 |  |
| 2026-12-07 03:34:23 | Urawa (Nilwala Ganga) | 1.97 | 🟢 Normal | -14.400 |  |
| 2026-12-07 03:25:37 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-07 03:25:18 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 03:22:06 | Ellagawa (Kalu Ganga) | 6.12 | 🟢 Normal | 0.045 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 03:07:23 | Manampitiya (Mahaweli Ganga) | 4.63 | 🟠 Minor Flood | 0.046 | 🔺 Rising |
| 2026-12-07 03:02:38 | Panadugama (Nilwala Ganga) | 6.20 | 🟠 Minor Flood | 0.036 | 🔺 Rising |
| 2026-12-07 03:02:04 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-07 04:01:43 | Thalgahagoda (Nilwala Ganga) | 1.60 | 🟡 Alert | 0.000 |  |
| 2026-12-07 03:05:47 | Thaldena (Mahaweli Ganga) | 1.70 | 🟢 Normal | 504.000 | 🔺 Rising |
| 2026-12-07 03:07:22 | Thawalama (Gin Ganga) | 3.30 | 🟢 Normal | 6.429 | 🔺 Rising |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-07 03:05:50 | Badalgama (Maha Oya) | 4.00 | 🟢 Normal | 0.250 | 🔺 Rising |
| 2026-12-07 04:01:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.41 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-07 03:07:33 | Katharagama (Menik Ganga) | 0.22 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-07 03:07:53 | Hanwella (Kelani Ganga) | 2.45 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2026-12-07 03:07:01 | Wellawaya (Kirindi Oya) | 1.22 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-07 03:04:04 | Siyambalanduwa (Heda Oya) | 3.15 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-07 04:02:21 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-07 01:03:19 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-07 03:06:16 | Baddegama (Gin Ganga) | 2.64 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 04:01:41 | Thanamalwila (Kirindi Oya) | 1.18 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 03:04:50 | Nakkala (Kumbukkan Oya) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-07 03:01:55 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 02:03:31 | Norwood (Kelani Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-07 03:07:46 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-07 04:02:41 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 04:01:17 | Holombuwa (Kelani Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-07 03:25:37 | Rathnapura (Kalu Ganga) | 2.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-07 03:02:53 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.020 |  |
| 2026-12-07 03:03:26 | Nawalapitiya (Mahaweli Ganga) | 1.40 | 🟢 Normal | -0.020 |  |
| 2026-12-07 04:02:37 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.040 |  |
| 2026-12-07 04:00:59 | Moragaswewa (Deduru Oya) | 4.25 | 🟢 Normal | -0.070 |  |
| 2026-12-07 04:01:36 | Moraketiya (Walawe Ganga) | 2.11 | 🟢 Normal | -0.081 |  |
| 2026-12-07 03:58:25 | Magura (Kalu Ganga) | 2.25 | 🟢 Normal | -0.098 |  |
| 2026-12-07 04:01:45 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | -0.107 |  |
| 2026-12-07 04:01:07 | Glencourse (Kelani Ganga) | 10.80 | 🟢 Normal | -0.112 |  |
| 2026-12-07 03:05:43 | Peradeniya (Mahaweli Ganga) | 3.52 | 🟢 Normal | -0.121 |  |
| 2026-12-07 03:03:11 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.244 |  |
| 2026-12-07 04:01:05 | Pitabeddara (Nilwala Ganga) | 2.60 | 🟢 Normal | -0.407 |  |
| 2026-12-07 04:02:12 | Giriulla (Maha Oya) | 2.00 | 🟢 Normal | -1.166 |  |
| 2026-12-07 03:35:04 | Urawa (Nilwala Ganga) | 1.82 | 🟢 Normal | -14.400 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)