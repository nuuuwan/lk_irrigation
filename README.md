# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_01:31:39-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,659 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 01:31:39 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:20:15 | Putupaula (Kalu Ganga) | 1.28 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-16 01:18:45 | Thawalama (Gin Ganga) | 2.57 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-16 01:17:45 | Panadugama (Nilwala Ganga) | 4.34 | 🟢 Normal | -0.040 |  |
| 2026-12-16 01:09:35 | Hanwella (Kelani Ganga) | 3.03 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-16 01:08:48 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:06:31 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-16 01:06:23 | Ellagawa (Kalu Ganga) | 7.20 | 🟢 Normal | -0.063 |  |
| 2026-12-16 01:06:04 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | -0.010 |  |
| 2026-12-16 01:06:01 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.021 |  |
| 2026-12-16 01:05:56 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 01:05:34 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.094 |  |
| 2026-12-16 01:05:24 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:04:57 | Manampitiya (Mahaweli Ganga) | 3.15 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-16 01:03:42 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 01:03:40 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-16 01:02:52 | Glencourse (Kelani Ganga) | 11.25 | 🟢 Normal | -0.029 |  |
| 2026-12-16 01:02:32 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:02:27 | Deraniyagala (Kelani Ganga) | 1.23 | 🟢 Normal | -0.032 |  |
| 2026-12-16 01:02:05 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | -0.021 |  |
| 2026-12-16 01:01:42 | Rathnapura (Kalu Ganga) | 2.67 | 🟢 Normal | -0.052 |  |
| 2026-12-16 01:01:40 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:01:35 | Giriulla (Maha Oya) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-12-16 01:01:23 | Moragaswewa (Deduru Oya) | 3.18 | 🟢 Normal | -0.045 |  |
| 2026-12-16 01:01:21 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.041 |  |
| 2026-12-16 01:01:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.45 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 01:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-16 01:00:29 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.073 | 🔺 Rising |
| 2026-12-16 01:00:15 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:00:12 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 01:00:29 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.073 | 🔺 Rising |
| 2026-12-16 01:04:57 | Manampitiya (Mahaweli Ganga) | 3.15 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-16 01:18:45 | Thawalama (Gin Ganga) | 2.57 | 🟢 Normal | 0.131 | 🔺 Rising |
| 2026-12-16 01:06:31 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-16 01:09:35 | Hanwella (Kelani Ganga) | 3.03 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-16 01:03:40 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-16 01:01:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.45 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 01:05:56 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 00:19:31 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-16 01:03:42 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 01:20:15 | Putupaula (Kalu Ganga) | 1.28 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-16 01:00:15 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:05:19 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:08:48 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:02:32 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:05:24 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:00:12 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:03:38 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:31:39 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 01:01:40 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:12 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:02 | Nakkala (Kumbukkan Oya) | 1.41 | 🟢 Normal | -0.009 |  |
| 2026-12-16 01:06:04 | Badalgama (Maha Oya) | 3.31 | 🟢 Normal | -0.010 |  |
| 2026-12-16 01:01:35 | Giriulla (Maha Oya) | 2.18 | 🟢 Normal | -0.010 |  |
| 2026-12-16 01:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-16 00:10:34 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.019 |  |
| 2026-12-16 01:02:05 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | -0.021 |  |
| 2026-12-16 01:06:01 | Holombuwa (Kelani Ganga) | 0.88 | 🟢 Normal | -0.021 |  |
| 2026-12-16 01:02:52 | Glencourse (Kelani Ganga) | 11.25 | 🟢 Normal | -0.029 |  |
| 2026-12-16 01:02:27 | Deraniyagala (Kelani Ganga) | 1.23 | 🟢 Normal | -0.032 |  |
| 2026-12-16 01:17:45 | Panadugama (Nilwala Ganga) | 4.34 | 🟢 Normal | -0.040 |  |
| 2026-12-16 01:01:21 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.041 |  |
| 2026-12-16 01:01:23 | Moragaswewa (Deduru Oya) | 3.18 | 🟢 Normal | -0.045 |  |
| 2026-12-16 01:01:42 | Rathnapura (Kalu Ganga) | 2.67 | 🟢 Normal | -0.052 |  |
| 2026-12-16 01:06:23 | Ellagawa (Kalu Ganga) | 7.20 | 🟢 Normal | -0.063 |  |
| 2026-12-16 01:05:34 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.094 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)