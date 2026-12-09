# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_13:18:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,863 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🔴 Padiyathalawa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 13:18:02 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.009 |  |
| 2026-12-09 13:08:53 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:07:57 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:07:34 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-09 13:07:09 | Badalgama (Maha Oya) | 4.53 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:06:53 | Thalgahagoda (Nilwala Ganga) | 1.62 | 🟡 Alert | -0.012 |  |
| 2026-12-09 13:06:11 | Galgamuwa (Mee Oya) | 5.67 | 🟡 Alert | -0.052 |  |
| 2026-12-09 13:05:47 | Holombuwa (Kelani Ganga) | 1.60 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-09 13:05:33 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | -0.096 |  |
| 2026-12-09 13:05:19 | Katharagama (Menik Ganga) | 1.68 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-09 13:05:03 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 13:04:55 | Horowpothana (Yan Oya) | 7.40 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-09 13:04:51 | Dunamale (Aththanagalu Oya) | 2.56 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:04:42 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-09 13:04:28 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.033 |  |
| 2026-12-09 13:03:55 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:03:47 | Glencourse (Kelani Ganga) | 10.95 | 🟢 Normal | -0.011 |  |
| 2026-12-09 13:03:39 | Panadugama (Nilwala Ganga) | 4.58 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:03:38 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.005 |  |
| 2026-12-09 13:03:37 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:03:20 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:03:03 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | -0.030 |  |
| 2026-12-09 13:02:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.29 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:02:43 | Giriulla (Maha Oya) | 3.77 | 🟢 Normal | -0.010 |  |
| 2026-12-09 13:02:41 | Manampitiya (Mahaweli Ganga) | 5.61 | 🟠 Minor Flood | 0.030 | 🔺 Rising |
| 2026-12-09 13:02:29 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.041 |  |
| 2026-12-09 13:02:07 | Thanamalwila (Kirindi Oya) | 1.85 | 🟢 Normal | -0.032 |  |
| 2026-12-09 13:02:07 | Moragaswewa (Deduru Oya) | 7.96 | 🔴 Major Flood | -0.039 |  |
| 2026-12-09 13:01:51 | Nagalagam Street (Kelani Ganga) | 0.53 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-09 13:01:49 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.040 |  |
| 2026-12-09 13:01:42 | Nakkala (Kumbukkan Oya) | 3.70 | 🟢 Normal | 0.422 | 🔺 Rising |
| 2026-12-09 13:01:38 | Padiyathalawa (Maduru Oya) | 6.10 | 🔴 Major Flood | -0.526 |  |
| 2026-12-09 13:01:36 | Thaldena (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.093 |  |
| 2026-12-09 13:01:21 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:01:20 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:01:14 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-09 13:00:42 | Thanthirimale (Malwathu Oya) | 5.15 | 🟡 Alert | 0.060 | 🔺 Rising |
| 2026-12-09 13:00:26 | Weraganthota (Mahaweli Ganga) | 4.88 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:00:10 | Siyambalanduwa (Heda Oya) | 2.74 | 🟢 Normal | 0.247 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 13:02:07 | Moragaswewa (Deduru Oya) | 7.96 | 🔴 Major Flood | -0.039 |  |
| 2026-12-09 13:01:38 | Padiyathalawa (Maduru Oya) | 6.10 | 🔴 Major Flood | -0.526 |  |
| 2026-12-09 13:02:41 | Manampitiya (Mahaweli Ganga) | 5.61 | 🟠 Minor Flood | 0.030 | 🔺 Rising |
| 2026-12-09 13:00:42 | Thanthirimale (Malwathu Oya) | 5.15 | 🟡 Alert | 0.060 | 🔺 Rising |
| 2026-12-09 13:04:55 | Horowpothana (Yan Oya) | 7.40 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-09 13:06:53 | Thalgahagoda (Nilwala Ganga) | 1.62 | 🟡 Alert | -0.012 |  |
| 2026-12-09 13:06:11 | Galgamuwa (Mee Oya) | 5.67 | 🟡 Alert | -0.052 |  |
| 2026-12-09 13:01:42 | Nakkala (Kumbukkan Oya) | 3.70 | 🟢 Normal | 0.422 | 🔺 Rising |
| 2026-12-09 13:00:10 | Siyambalanduwa (Heda Oya) | 2.74 | 🟢 Normal | 0.247 | 🔺 Rising |
| 2026-12-09 13:04:42 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-09 13:01:51 | Nagalagam Street (Kelani Ganga) | 0.53 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-09 13:05:47 | Holombuwa (Kelani Ganga) | 1.60 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-09 13:05:03 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-09 13:05:19 | Katharagama (Menik Ganga) | 1.68 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-09 13:07:34 | Thawalama (Gin Ganga) | 1.86 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-09 13:00:26 | Weraganthota (Mahaweli Ganga) | 4.88 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:03:37 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:01:21 | Nawalapitiya (Mahaweli Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:03:20 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:07:57 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:01:20 | Moraketiya (Walawe Ganga) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:07:09 | Badalgama (Maha Oya) | 4.53 | 🟢 Normal | 0.000 |  |
| 2026-12-09 13:03:38 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.005 |  |
| 2026-12-09 13:18:02 | Urawa (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.009 |  |
| 2026-12-09 13:02:43 | Giriulla (Maha Oya) | 3.77 | 🟢 Normal | -0.010 |  |
| 2026-12-09 13:01:14 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-09 13:03:47 | Glencourse (Kelani Ganga) | 10.95 | 🟢 Normal | -0.011 |  |
| 2026-12-09 13:04:51 | Dunamale (Aththanagalu Oya) | 2.56 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:03:39 | Panadugama (Nilwala Ganga) | 4.58 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:03:55 | Pitabeddara (Nilwala Ganga) | 1.47 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:02:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.29 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:08:53 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-09 13:03:03 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | -0.030 |  |
| 2026-12-09 13:02:07 | Thanamalwila (Kirindi Oya) | 1.85 | 🟢 Normal | -0.032 |  |
| 2026-12-09 13:04:28 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.033 |  |
| 2026-12-09 13:01:49 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.040 |  |
| 2026-12-09 13:02:29 | Hanwella (Kelani Ganga) | 2.85 | 🟢 Normal | -0.041 |  |
| 2026-12-09 13:01:36 | Thaldena (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.093 |  |
| 2026-12-09 13:05:33 | Peradeniya (Mahaweli Ganga) | 4.00 | 🟢 Normal | -0.096 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)