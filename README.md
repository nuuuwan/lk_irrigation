# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_04:31:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,167 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 04:31:15 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:18:43 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.032 |  |
| 2026-12-12 04:16:38 | Rathnapura (Kalu Ganga) | 1.37 | 🟢 Normal | -0.009 |  |
| 2026-12-12 04:11:08 | Magura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-12 04:10:59 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | -0.026 |  |
| 2026-12-12 04:10:39 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 04:09:59 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 04:07:06 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:06:02 | Moraketiya (Walawe Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:06:02 | Pitabeddara (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:04:16 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-12 04:04:09 | Hanwella (Kelani Ganga) | 1.58 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-12 04:03:38 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:03:08 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.020 |  |
| 2026-12-12 04:02:49 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:02:45 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:02:18 | Moragaswewa (Deduru Oya) | 1.66 | 🟢 Normal | -0.011 |  |
| 2026-12-12 04:02:16 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:02:06 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:02:06 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 04:01:44 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | -0.023 |  |
| 2026-12-12 04:01:35 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:01:26 | Manampitiya (Mahaweli Ganga) | 3.31 | 🟡 Alert | -0.074 |  |
| 2026-12-12 04:01:21 | Ellagawa (Kalu Ganga) | 4.94 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:01:15 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:01:11 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:01:10 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:01:03 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:00:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 0.140 | 🔺 Rising |
| 2026-12-12 04:00:13 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:00:06 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-12 04:01:26 | Manampitiya (Mahaweli Ganga) | 3.31 | 🟡 Alert | -0.074 |  |
| 2026-12-12 04:00:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 0.140 | 🔺 Rising |
| 2026-12-12 04:04:16 | Putupaula (Kalu Ganga) | 0.67 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-12 04:04:09 | Hanwella (Kelani Ganga) | 1.58 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-12 03:10:39 | Baddegama (Gin Ganga) | 1.21 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 04:02:06 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 04:10:39 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 04:09:59 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 04:01:10 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:31:15 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:02:45 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:06:02 | Pitabeddara (Nilwala Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:02:06 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:01:21 | Ellagawa (Kalu Ganga) | 4.94 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:01:15 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:03:38 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:06:02 | Moraketiya (Walawe Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-12 03:02:40 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:02:49 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:01:11 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 04:11:08 | Magura (Kalu Ganga) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-12 04:16:38 | Rathnapura (Kalu Ganga) | 1.37 | 🟢 Normal | -0.009 |  |
| 2026-12-12 04:07:06 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:12:02 | Dunamale (Aththanagalu Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:00:06 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-12 03:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:00:13 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:01:35 | Badalgama (Maha Oya) | 3.04 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:02:16 | Thanamalwila (Kirindi Oya) | 1.03 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:01:03 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | -0.010 |  |
| 2026-12-12 04:02:18 | Moragaswewa (Deduru Oya) | 1.66 | 🟢 Normal | -0.011 |  |
| 2026-12-12 03:13:57 | Panadugama (Nilwala Ganga) | 3.47 | 🟢 Normal | -0.015 |  |
| 2026-12-12 04:03:08 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.020 |  |
| 2026-12-12 04:01:44 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | -0.023 |  |
| 2026-12-12 04:10:59 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | -0.026 |  |
| 2026-12-12 04:18:43 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.032 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)