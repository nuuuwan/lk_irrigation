# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_14:27:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,902 measurements** from **39** stations.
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
| 2026-12-09 14:27:39 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.009 |  |
| 2026-12-09 14:10:47 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 14:10:17 | Thalgahagoda (Nilwala Ganga) | 1.61 | 🟡 Alert | -0.009 |  |
| 2026-12-09 14:08:56 | Padiyathalawa (Maduru Oya) | 5.50 | 🟠 Minor Flood | -0.535 |  |
| 2026-12-09 14:08:14 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 14:07:10 | Moragaswewa (Deduru Oya) | 7.95 | 🔴 Major Flood | -0.009 |  |
| 2026-12-09 14:06:43 | Dunamale (Aththanagalu Oya) | 2.54 | 🟢 Normal | -0.019 |  |
| 2026-12-09 14:06:16 | Panadugama (Nilwala Ganga) | 4.53 | 🟢 Normal | -0.048 |  |
| 2026-12-09 14:06:15 | Holombuwa (Kelani Ganga) | 1.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 14:05:59 | Thanamalwila (Kirindi Oya) | 1.82 | 🟢 Normal | -0.028 |  |
| 2026-12-09 14:05:47 | Horowpothana (Yan Oya) | 7.43 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-09 14:05:09 | Magura (Kalu Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-09 14:04:37 | Badalgama (Maha Oya) | 4.48 | 🟢 Normal | -0.052 |  |
| 2026-12-09 14:04:35 | Galgamuwa (Mee Oya) | 5.62 | 🟡 Alert | -0.051 |  |
| 2026-12-09 14:04:35 | Ellagawa (Kalu Ganga) | 5.52 | 🟢 Normal | -0.010 |  |
| 2026-12-09 14:03:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | -0.029 |  |
| 2026-12-09 14:03:38 | Thanthirimale (Malwathu Oya) | 5.17 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-09 14:03:32 | Weraganthota (Mahaweli Ganga) | 4.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 14:03:30 | Nakkala (Kumbukkan Oya) | 3.80 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-09 14:03:19 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:03:13 | Katharagama (Menik Ganga) | 1.82 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-09 14:03:08 | Giriulla (Maha Oya) | 3.74 | 🟢 Normal | -0.030 |  |
| 2026-12-09 14:03:00 | Hanwella (Kelani Ganga) | 2.81 | 🟢 Normal | -0.040 |  |
| 2026-12-09 14:02:52 | Glencourse (Kelani Ganga) | 10.93 | 🟢 Normal | -0.020 |  |
| 2026-12-09 14:02:28 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:02:14 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | -0.010 |  |
| 2026-12-09 14:02:14 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:02:08 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 14:02:04 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:01:50 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-09 14:01:49 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:01:43 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | -0.233 |  |
| 2026-12-09 14:01:35 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:01:27 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 14:01:21 | Pitabeddara (Nilwala Ganga) | 1.45 | 🟢 Normal | -0.021 |  |
| 2026-12-09 14:01:19 | Manampitiya (Mahaweli Ganga) | 5.63 | 🟠 Minor Flood | 0.020 | 🔺 Rising |
| 2026-12-09 14:01:14 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:01:11 | Thaldena (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.040 |  |
| 2026-12-09 14:00:19 | Siyambalanduwa (Heda Oya) | 2.96 | 🟢 Normal | 0.219 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 14:07:10 | Moragaswewa (Deduru Oya) | 7.95 | 🔴 Major Flood | -0.009 |  |
| 2026-12-09 14:01:19 | Manampitiya (Mahaweli Ganga) | 5.63 | 🟠 Minor Flood | 0.020 | 🔺 Rising |
| 2026-12-09 14:08:56 | Padiyathalawa (Maduru Oya) | 5.50 | 🟠 Minor Flood | -0.535 |  |
| 2026-12-09 14:05:47 | Horowpothana (Yan Oya) | 7.43 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-09 14:03:38 | Thanthirimale (Malwathu Oya) | 5.17 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-09 14:10:17 | Thalgahagoda (Nilwala Ganga) | 1.61 | 🟡 Alert | -0.009 |  |
| 2026-12-09 14:04:35 | Galgamuwa (Mee Oya) | 5.62 | 🟡 Alert | -0.051 |  |
| 2026-12-09 14:00:19 | Siyambalanduwa (Heda Oya) | 2.96 | 🟢 Normal | 0.219 | 🔺 Rising |
| 2026-12-09 14:03:13 | Katharagama (Menik Ganga) | 1.82 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-09 14:03:30 | Nakkala (Kumbukkan Oya) | 3.80 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-09 14:01:50 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-09 14:01:27 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 14:10:47 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 14:06:15 | Holombuwa (Kelani Ganga) | 1.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 14:08:14 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 14:02:08 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 14:03:32 | Weraganthota (Mahaweli Ganga) | 4.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 14:02:14 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:02:04 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:02:28 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:03:19 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:01:35 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:01:14 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:01:49 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-09 14:27:39 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.009 |  |
| 2026-12-09 14:04:35 | Ellagawa (Kalu Ganga) | 5.52 | 🟢 Normal | -0.010 |  |
| 2026-12-09 14:02:14 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | -0.010 |  |
| 2026-12-09 14:05:09 | Magura (Kalu Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-09 14:06:43 | Dunamale (Aththanagalu Oya) | 2.54 | 🟢 Normal | -0.019 |  |
| 2026-12-09 14:02:52 | Glencourse (Kelani Ganga) | 10.93 | 🟢 Normal | -0.020 |  |
| 2026-12-09 14:01:21 | Pitabeddara (Nilwala Ganga) | 1.45 | 🟢 Normal | -0.021 |  |
| 2026-12-09 14:05:59 | Thanamalwila (Kirindi Oya) | 1.82 | 🟢 Normal | -0.028 |  |
| 2026-12-09 14:03:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | -0.029 |  |
| 2026-12-09 14:03:08 | Giriulla (Maha Oya) | 3.74 | 🟢 Normal | -0.030 |  |
| 2026-12-09 14:03:00 | Hanwella (Kelani Ganga) | 2.81 | 🟢 Normal | -0.040 |  |
| 2026-12-09 14:01:11 | Thaldena (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.040 |  |
| 2026-12-09 14:06:16 | Panadugama (Nilwala Ganga) | 4.53 | 🟢 Normal | -0.048 |  |
| 2026-12-09 14:04:37 | Badalgama (Maha Oya) | 4.48 | 🟢 Normal | -0.052 |  |
| 2026-12-09 14:01:43 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | -0.233 |  |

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

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)