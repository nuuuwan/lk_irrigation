# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_03:28:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,862 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 03:28:37 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:24:33 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | -0.017 |  |
| 2026-12-05 03:22:55 | Thawalama (Gin Ganga) | 3.22 | 🟢 Normal | -17.053 |  |
| 2026-12-05 03:22:36 | Thawalama (Gin Ganga) | 3.31 | 🟢 Normal | -17.053 |  |
| 2026-12-05 03:20:17 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-05 03:17:04 | Panadugama (Nilwala Ganga) | 5.17 | 🟡 Alert | -0.057 |  |
| 2026-12-05 03:09:35 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | -0.018 |  |
| 2026-12-05 03:08:24 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:07:41 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | -0.020 |  |
| 2026-12-05 03:06:44 | Peradeniya (Mahaweli Ganga) | 2.54 | 🟢 Normal | -0.110 |  |
| 2026-12-05 03:06:42 | Hanwella (Kelani Ganga) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-12-05 03:06:30 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.057 |  |
| 2026-12-05 03:06:18 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:06:13 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 03:05:30 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-12-05 03:05:12 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -36.000 |  |
| 2026-12-05 03:05:11 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -36.000 |  |
| 2026-12-05 03:05:09 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -36.000 |  |
| 2026-12-05 03:04:53 | Manampitiya (Mahaweli Ganga) | 2.16 | 🟢 Normal | -0.043 |  |
| 2026-12-05 03:04:49 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-05 03:04:39 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:04:33 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-05 03:04:06 | Urawa (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:04:05 | Badalgama (Maha Oya) | 2.81 | 🟢 Normal | -0.019 |  |
| 2026-12-05 03:03:15 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-05 03:02:58 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 03:02:45 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.062 |  |
| 2026-12-05 03:02:35 | Glencourse (Kelani Ganga) | 10.12 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-05 03:02:23 | Moragaswewa (Deduru Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:02:07 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | -0.022 |  |
| 2026-12-05 03:01:10 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:01:09 | Padiyathalawa (Maduru Oya) | 2.20 | 🟢 Normal | 0.213 | 🔺 Rising |
| 2026-12-05 03:01:06 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.076 |  |
| 2026-12-05 03:00:47 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:00:45 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-05 03:00:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.18 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-05 02:53:11 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.076 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 03:00:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.18 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-05 03:00:45 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-05 01:01:06 | Magura (Kalu Ganga) | 4.47 | 🟡 Alert | -0.032 |  |
| 2026-12-05 03:17:04 | Panadugama (Nilwala Ganga) | 5.17 | 🟡 Alert | -0.057 |  |
| 2026-12-05 03:01:09 | Padiyathalawa (Maduru Oya) | 2.20 | 🟢 Normal | 0.213 | 🔺 Rising |
| 2026-12-05 03:02:35 | Glencourse (Kelani Ganga) | 10.12 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 03:02:58 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 03:04:49 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-05 03:03:15 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-05 03:20:17 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-05 03:06:13 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 03:08:24 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:01:10 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:02:23 | Moragaswewa (Deduru Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-05 02:15:03 | Baddegama (Gin Ganga) | 2.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:28:37 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:04:39 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:04:06 | Urawa (Nilwala Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:06:18 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-05 03:06:42 | Hanwella (Kelani Ganga) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-12-05 03:05:30 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | -0.010 |  |
| 2026-12-05 03:04:33 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-05 02:05:01 | Putupaula (Kalu Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-05 03:24:33 | Dunamale (Aththanagalu Oya) | 2.20 | 🟢 Normal | -0.017 |  |
| 2026-12-05 03:09:35 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | -0.018 |  |
| 2026-12-05 03:04:05 | Badalgama (Maha Oya) | 2.81 | 🟢 Normal | -0.019 |  |
| 2026-12-05 03:07:41 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | -0.020 |  |
| 2026-12-05 03:02:07 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | -0.022 |  |
| 2026-12-05 03:04:53 | Manampitiya (Mahaweli Ganga) | 2.16 | 🟢 Normal | -0.043 |  |
| 2026-12-05 00:01:05 | Horowpothana (Yan Oya) | 3.54 | 🟢 Normal | -0.050 |  |
| 2026-12-05 03:06:30 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.057 |  |
| 2026-12-05 03:02:45 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.062 |  |
| 2026-12-05 03:01:06 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | -0.076 |  |
| 2026-12-05 03:06:44 | Peradeniya (Mahaweli Ganga) | 2.54 | 🟢 Normal | -0.110 |  |
| 2026-12-05 03:22:55 | Thawalama (Gin Ganga) | 3.22 | 🟢 Normal | -17.053 |  |
| 2026-12-05 03:05:12 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)