# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_00:15:49-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,031 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 00:15:49 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.008 |  |
| 2026-12-12 00:15:05 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 00:14:21 | Baddegama (Gin Ganga) | 1.15 | 🟢 Normal | -0.017 |  |
| 2026-12-12 00:11:53 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | -0.009 |  |
| 2026-12-12 00:10:30 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:07:37 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-12 00:07:08 | Hanwella (Kelani Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:06:22 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:06:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:05:55 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | -0.011 |  |
| 2026-12-12 00:04:53 | Manampitiya (Mahaweli Ganga) | 3.51 | 🟡 Alert | -0.047 |  |
| 2026-12-12 00:04:43 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:04:29 | Rathnapura (Kalu Ganga) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:04:20 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:04:12 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.558 |  |
| 2026-12-12 00:04:06 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:04:02 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:03:38 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-12 00:03:14 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | -0.011 |  |
| 2026-12-12 00:02:53 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:53 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-12 00:02:42 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:40 | Thanamalwila (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:39 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:29 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:24 | Moragaswewa (Deduru Oya) | 1.77 | 🟢 Normal | -0.030 |  |
| 2026-12-12 00:02:14 | Badalgama (Maha Oya) | 3.08 | 🟢 Normal | -0.020 |  |
| 2026-12-12 00:02:10 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:01:53 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:01:47 | Dunamale (Aththanagalu Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:01:30 | Thalgahagoda (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.156 |  |
| 2026-12-12 00:01:30 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.022 |  |
| 2026-12-12 00:01:16 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:01:13 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:01:00 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:00:06 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-12 00:04:53 | Manampitiya (Mahaweli Ganga) | 3.51 | 🟡 Alert | -0.047 |  |
| 2026-12-12 00:02:53 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-12 00:07:37 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-12 00:15:05 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 00:01:53 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:06:22 | Wellawaya (Kirindi Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:01:00 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:53 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:10 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:42 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:10:30 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:29 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:04:43 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:04:06 | Katharagama (Menik Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:04:02 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:39 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:04:20 | Urawa (Nilwala Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:01:16 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:02:40 | Thanamalwila (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:06:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-12 00:15:49 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.008 |  |
| 2026-12-12 00:11:53 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | -0.009 |  |
| 2026-12-12 00:07:08 | Hanwella (Kelani Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:00:06 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:04:29 | Rathnapura (Kalu Ganga) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:01:47 | Dunamale (Aththanagalu Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:01:13 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-12 00:03:38 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | -0.011 |  |
| 2026-12-12 00:05:55 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | -0.011 |  |
| 2026-12-12 00:03:14 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | -0.011 |  |
| 2026-12-12 00:14:21 | Baddegama (Gin Ganga) | 1.15 | 🟢 Normal | -0.017 |  |
| 2026-12-12 00:02:14 | Badalgama (Maha Oya) | 3.08 | 🟢 Normal | -0.020 |  |
| 2026-12-12 00:01:30 | Giriulla (Maha Oya) | 1.88 | 🟢 Normal | -0.022 |  |
| 2026-12-12 00:02:24 | Moragaswewa (Deduru Oya) | 1.77 | 🟢 Normal | -0.030 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-11 18:02:53 | Galgamuwa (Mee Oya) | 1.68 | 🟢 Normal | -0.054 |  |
| 2026-12-12 00:01:30 | Thalgahagoda (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.156 |  |
| 2026-12-12 00:04:12 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.558 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)