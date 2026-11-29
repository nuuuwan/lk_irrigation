# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_09:12:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,731 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Dunamale — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 09:12:38 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | -0.009 |  |
| 2026-11-29 09:11:35 | Padiyathalawa (Maduru Oya) | 0.54 | 🟢 Normal | -0.011 |  |
| 2026-11-29 09:07:15 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:06:19 | Panadugama (Nilwala Ganga) | 5.38 | 🟡 Alert | -0.041 |  |
| 2026-11-29 09:05:10 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:05:03 | Kithulgala (Kelani Ganga) | 1.25 | 🟢 Normal | -0.482 |  |
| 2026-11-29 09:04:57 | Magura (Kalu Ganga) | 3.19 | 🟢 Normal | -0.098 |  |
| 2026-11-29 09:04:46 | Manampitiya (Mahaweli Ganga) | 1.73 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-11-29 09:04:40 | Glencourse (Kelani Ganga) | 10.80 | 🟢 Normal | -0.105 |  |
| 2026-11-29 09:04:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | -0.020 |  |
| 2026-11-29 09:04:02 | Putupaula (Kalu Ganga) | 1.48 | 🟢 Normal | -0.031 |  |
| 2026-11-29 09:03:51 | Thanthirimale (Malwathu Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:03:50 | Pitabeddara (Nilwala Ganga) | 1.75 | 🟢 Normal | -0.076 |  |
| 2026-11-29 09:03:42 | Kuda Oya (Kirindi Oya) | 1.98 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:03:19 | Nakkala (Kumbukkan Oya) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:02:52 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | -0.070 |  |
| 2026-11-29 09:02:51 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 09:02:49 | Urawa (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.012 |  |
| 2026-11-29 09:02:43 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:02:42 | Thanamalwila (Kirindi Oya) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:02:34 | Thaldena (Mahaweli Ganga) | 0.53 | 🟢 Normal | -0.042 |  |
| 2026-11-29 09:02:33 | Thawalama (Gin Ganga) | 2.24 | 🟢 Normal | -0.032 |  |
| 2026-11-29 09:02:32 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:02:29 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:02:26 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.106 |  |
| 2026-11-29 09:02:20 | Rathnapura (Kalu Ganga) | 3.82 | 🟢 Normal | -0.189 |  |
| 2026-11-29 09:02:17 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | -0.011 |  |
| 2026-11-29 09:02:17 | Badalgama (Maha Oya) | 3.16 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:02:17 | Ellagawa (Kalu Ganga) | 6.89 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-11-29 09:02:17 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-11-29 09:02:17 | Dunamale (Aththanagalu Oya) | 3.46 | 🟡 Alert | 0.000 |  |
| 2026-11-29 09:02:12 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.121 |  |
| 2026-11-29 09:02:10 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:01:24 | Moraketiya (Walawe Ganga) | 3.70 | 🟡 Alert | 0.548 | 🔺 Rising |
| 2026-11-29 09:01:09 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-11-29 09:00:43 | Weraganthota (Mahaweli Ganga) | -1.71 | 🟢 Normal | -0.114 |  |
| 2026-11-29 09:00:17 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.020 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 09:01:24 | Moraketiya (Walawe Ganga) | 3.70 | 🟡 Alert | 0.548 | 🔺 Rising |
| 2026-11-29 09:02:17 | Dunamale (Aththanagalu Oya) | 3.46 | 🟡 Alert | 0.000 |  |
| 2026-11-29 09:06:19 | Panadugama (Nilwala Ganga) | 5.38 | 🟡 Alert | -0.041 |  |
| 2026-11-29 09:01:09 | Peradeniya (Mahaweli Ganga) | 2.60 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-11-29 09:04:46 | Manampitiya (Mahaweli Ganga) | 1.73 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-11-29 09:02:17 | Ellagawa (Kalu Ganga) | 6.89 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-11-29 09:00:17 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-29 09:02:51 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 09:03:35 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:02:32 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:02:43 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:07:15 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:05:10 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:02:10 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 09:12:38 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | -0.009 |  |
| 2026-11-29 09:03:51 | Thanthirimale (Malwathu Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:03:19 | Nakkala (Kumbukkan Oya) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:02:42 | Thanamalwila (Kirindi Oya) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:03:42 | Kuda Oya (Kirindi Oya) | 1.98 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:02:29 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:02:17 | Badalgama (Maha Oya) | 3.16 | 🟢 Normal | -0.010 |  |
| 2026-11-29 09:02:17 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | -0.011 |  |
| 2026-11-29 09:11:35 | Padiyathalawa (Maduru Oya) | 0.54 | 🟢 Normal | -0.011 |  |
| 2026-11-29 09:02:49 | Urawa (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.012 |  |
| 2026-11-29 09:04:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.90 | 🟢 Normal | -0.020 |  |
| 2026-11-29 09:02:17 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-11-29 09:04:02 | Putupaula (Kalu Ganga) | 1.48 | 🟢 Normal | -0.031 |  |
| 2026-11-29 09:02:33 | Thawalama (Gin Ganga) | 2.24 | 🟢 Normal | -0.032 |  |
| 2026-11-29 09:02:34 | Thaldena (Mahaweli Ganga) | 0.53 | 🟢 Normal | -0.042 |  |
| 2026-11-29 09:02:52 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | -0.070 |  |
| 2026-11-29 09:03:50 | Pitabeddara (Nilwala Ganga) | 1.75 | 🟢 Normal | -0.076 |  |
| 2026-11-29 09:04:57 | Magura (Kalu Ganga) | 3.19 | 🟢 Normal | -0.098 |  |
| 2026-11-29 09:04:40 | Glencourse (Kelani Ganga) | 10.80 | 🟢 Normal | -0.105 |  |
| 2026-11-29 09:02:26 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.106 |  |
| 2026-11-29 09:00:43 | Weraganthota (Mahaweli Ganga) | -1.71 | 🟢 Normal | -0.114 |  |
| 2026-11-29 09:02:12 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.121 |  |
| 2026-11-29 09:02:20 | Rathnapura (Kalu Ganga) | 3.82 | 🟢 Normal | -0.189 |  |
| 2026-11-29 09:05:03 | Kithulgala (Kelani Ganga) | 1.25 | 🟢 Normal | -0.482 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)