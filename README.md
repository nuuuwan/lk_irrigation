# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--02_23:05:19-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **331,934 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **23** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 23:05:19 | Urawa (Nilwala Ganga) | 1.76 | 🟢 Normal | -0.141 |  |
| 2026-12-02 23:04:55 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-02 23:04:30 | Thawalama (Gin Ganga) | 2.67 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 23:03:24 | Badalgama (Maha Oya) | 2.70 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 23:03:21 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:03:16 | Giriulla (Maha Oya) | 2.15 | 🟢 Normal | 0.213 | 🔺 Rising |
| 2026-12-02 23:03:07 | Yaka Wewa (Ma Oya) | 2.85 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-02 23:02:35 | Holombuwa (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:02:35 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.321 | 🔺 Rising |
| 2026-12-02 23:02:26 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | -0.020 |  |
| 2026-12-02 23:02:09 | Hanwella (Kelani Ganga) | 3.02 | 🟢 Normal | 0.374 | 🔺 Rising |
| 2026-12-02 23:02:07 | Nakkala (Kumbukkan Oya) | 1.01 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 23:01:48 | Thalgahagoda (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-02 23:01:29 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:01:25 | Moraketiya (Walawe Ganga) | 2.35 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 23:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.125 |  |
| 2026-12-02 23:01:22 | Glencourse (Kelani Ganga) | 12.10 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 23:01:21 | Rathnapura (Kalu Ganga) | 2.81 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-02 23:00:55 | Holombuwa (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:00:54 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:00:52 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:00:18 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-02 22:25:13 | Dunamale (Aththanagalu Oya) | 3.00 | 🟢 Normal | 0.321 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-02 22:04:50 | Panadugama (Nilwala Ganga) | 5.30 | 🟡 Alert | 0.074 | 🔺 Rising |
| 2026-12-02 22:04:20 | Magura (Kalu Ganga) | 4.60 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-02 23:02:09 | Hanwella (Kelani Ganga) | 3.02 | 🟢 Normal | 0.374 | 🔺 Rising |
| 2026-12-02 23:02:35 | Dunamale (Aththanagalu Oya) | 3.20 | 🟢 Normal | 0.321 | 🔺 Rising |
| 2026-12-02 23:03:16 | Giriulla (Maha Oya) | 2.15 | 🟢 Normal | 0.213 | 🔺 Rising |
| 2026-12-02 23:03:07 | Yaka Wewa (Ma Oya) | 2.85 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-02 22:01:28 | Pitabeddara (Nilwala Ganga) | 2.92 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-02 22:08:10 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-02 23:01:21 | Rathnapura (Kalu Ganga) | 2.81 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-02 22:12:58 | Baddegama (Gin Ganga) | 2.36 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-02 23:01:25 | Moraketiya (Walawe Ganga) | 2.35 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-02 23:04:55 | Manampitiya (Mahaweli Ganga) | 1.85 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-02 23:01:48 | Thalgahagoda (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-02 23:01:22 | Glencourse (Kelani Ganga) | 12.10 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-02 23:02:07 | Nakkala (Kumbukkan Oya) | 1.01 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-02 22:14:19 | Wellawaya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-02 21:00:38 | Peradeniya (Mahaweli Ganga) | 2.89 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-02 22:02:48 | Horowpothana (Yan Oya) | 4.86 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-02 23:03:24 | Badalgama (Maha Oya) | 2.70 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-02 22:03:39 | Thaldena (Mahaweli Ganga) | 0.52 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 23:04:30 | Thawalama (Gin Ganga) | 2.67 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-02 23:03:21 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:00:52 | Ellagawa (Kalu Ganga) | 5.94 | 🟢 Normal | 0.000 |  |
| 2026-12-02 22:03:14 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:00:54 | Siyambalanduwa (Heda Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-02 22:02:13 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:02:35 | Holombuwa (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:01:29 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:00:18 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-02 23:02:26 | Deraniyagala (Kelani Ganga) | 0.86 | 🟢 Normal | -0.020 |  |
| 2026-12-02 22:04:27 | Norwood (Kelani Ganga) | 0.98 | 🟢 Normal | -0.030 |  |
| 2026-12-02 22:03:16 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.031 |  |
| 2026-12-02 22:07:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.98 | 🟢 Normal | -0.032 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-02 22:06:33 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | -0.040 |  |
| 2026-12-02 23:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.63 | 🟢 Normal | -0.125 |  |
| 2026-12-02 23:05:19 | Urawa (Nilwala Ganga) | 1.76 | 🟢 Normal | -0.141 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)