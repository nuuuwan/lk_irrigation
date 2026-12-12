# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_13:04:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,502 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **25** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 13:04:33 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:04:00 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | -0.011 |  |
| 2026-12-12 13:03:47 | Katharagama (Menik Ganga) | 0.81 | 🟢 Normal | -0.170 |  |
| 2026-12-12 13:03:32 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:03:25 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:03:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 13:03:15 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | -0.040 |  |
| 2026-12-12 13:02:58 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | -0.033 |  |
| 2026-12-12 13:02:57 | Dunamale (Aththanagalu Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-12 13:02:55 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:02:48 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:02:39 | Ellagawa (Kalu Ganga) | 4.84 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:02:10 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:02:07 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 13:01:55 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:01:46 | Manampitiya (Mahaweli Ganga) | 3.20 | 🟡 Alert | -0.010 |  |
| 2026-12-12 13:01:45 | Thanthirimale (Malwathu Oya) | 6.35 | 🟡 Alert | -0.062 |  |
| 2026-12-12 13:01:39 | Siyambalanduwa (Heda Oya) | 2.03 | 🟢 Normal | -0.030 |  |
| 2026-12-12 13:01:36 | Thaldena (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-12 13:01:25 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | -0.010 |  |
| 2026-12-12 13:00:57 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-12 13:00:46 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:00:32 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-12 13:00:09 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.052 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 13:01:46 | Manampitiya (Mahaweli Ganga) | 3.20 | 🟡 Alert | -0.010 |  |
| 2026-12-12 13:01:45 | Thanthirimale (Malwathu Oya) | 6.35 | 🟡 Alert | -0.062 |  |
| 2026-12-12 13:01:36 | Thaldena (Mahaweli Ganga) | 1.38 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-12 13:00:09 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-12 12:05:17 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-12 12:00:57 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-12 13:00:57 | Padiyathalawa (Maduru Oya) | 1.20 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-12 13:02:07 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 12:20:47 | Horowpothana (Yan Oya) | 2.52 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 13:03:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 13:02:55 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:02:48 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:09:28 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:01:55 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:03:25 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:03:32 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:02:10 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:02:39 | Ellagawa (Kalu Ganga) | 4.84 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:44 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:00:46 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:03:49 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:04:33 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:20 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:02:09 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 12:06:54 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 13:02:57 | Dunamale (Aththanagalu Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:02:41 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | -0.010 |  |
| 2026-12-12 12:03:15 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | -0.010 |  |
| 2026-12-12 13:01:25 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | -0.010 |  |
| 2026-12-12 13:04:00 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | -0.011 |  |
| 2026-12-12 13:00:32 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | -0.011 |  |
| 2026-12-12 12:09:20 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | -0.019 |  |
| 2026-12-12 13:01:39 | Siyambalanduwa (Heda Oya) | 2.03 | 🟢 Normal | -0.030 |  |
| 2026-12-12 12:10:37 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.030 |  |
| 2026-12-12 12:01:49 | Moragaswewa (Deduru Oya) | 1.51 | 🟢 Normal | -0.031 |  |
| 2026-12-12 13:02:58 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | -0.033 |  |
| 2026-12-12 13:03:15 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | -0.040 |  |
| 2026-12-12 13:03:47 | Katharagama (Menik Ganga) | 0.81 | 🟢 Normal | -0.170 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)