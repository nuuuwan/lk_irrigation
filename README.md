# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_03:12:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,729 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 03:12:54 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.054 |  |
| 2026-12-16 03:11:57 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-16 03:10:49 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-16 03:08:55 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:08:15 | Hanwella (Kelani Ganga) | 3.10 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-16 03:07:48 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:07:21 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:07:17 | Ellagawa (Kalu Ganga) | 7.02 | 🟢 Normal | -0.083 |  |
| 2026-12-16 03:06:47 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:06:07 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | -0.022 |  |
| 2026-12-16 03:05:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.029 |  |
| 2026-12-16 03:05:27 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:05:18 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:04:34 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -36.000 |  |
| 2026-12-16 03:04:33 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -36.000 |  |
| 2026-12-16 03:04:26 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.017 |  |
| 2026-12-16 03:04:22 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.060 |  |
| 2026-12-16 03:03:36 | Peradeniya (Mahaweli Ganga) | 3.33 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:03:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.50 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-16 03:03:24 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:03:23 | Manampitiya (Mahaweli Ganga) | 3.00 | 🟡 Alert | -0.128 |  |
| 2026-12-16 03:03:17 | Rathnapura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.057 |  |
| 2026-12-16 03:03:09 | Giriulla (Maha Oya) | 2.16 | 🟢 Normal | -0.011 |  |
| 2026-12-16 03:03:08 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:02:54 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | -0.042 |  |
| 2026-12-16 03:02:10 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:01:52 | Moragaswewa (Deduru Oya) | 3.05 | 🟢 Normal | -0.080 |  |
| 2026-12-16 03:01:31 | Thaldena (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:01:17 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.021 |  |
| 2026-12-16 03:01:16 | Panadugama (Nilwala Ganga) | 4.35 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 03:01:09 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:00:55 | Glencourse (Kelani Ganga) | 11.20 | 🟢 Normal | -0.030 |  |
| 2026-12-16 03:00:52 | Nakkala (Kumbukkan Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:00:48 | Moraketiya (Walawe Ganga) | 3.12 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-16 03:00:43 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:00:12 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 03:00:48 | Moraketiya (Walawe Ganga) | 3.12 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-16 03:03:23 | Manampitiya (Mahaweli Ganga) | 3.00 | 🟡 Alert | -0.128 |  |
| 2026-12-16 03:10:49 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.119 | 🔺 Rising |
| 2026-12-16 03:03:27 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.50 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-16 03:01:16 | Panadugama (Nilwala Ganga) | 4.35 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 03:08:15 | Hanwella (Kelani Ganga) | 3.10 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-16 03:11:57 | Putupaula (Kalu Ganga) | 1.30 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-16 03:00:12 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:05:18 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:07:48 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:07:21 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:03:24 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 02:02:35 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:03:08 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:08:55 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:06:47 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:01:09 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 03:03:36 | Peradeniya (Mahaweli Ganga) | 3.33 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:05:27 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:00:52 | Nakkala (Kumbukkan Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:00:43 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:01:31 | Thaldena (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-16 03:03:09 | Giriulla (Maha Oya) | 2.16 | 🟢 Normal | -0.011 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-16 03:04:26 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.017 |  |
| 2026-12-16 03:01:17 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.021 |  |
| 2026-12-16 03:06:07 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | -0.022 |  |
| 2026-12-16 03:05:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.029 |  |
| 2026-12-16 03:00:55 | Glencourse (Kelani Ganga) | 11.20 | 🟢 Normal | -0.030 |  |
| 2026-12-16 03:02:54 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | -0.042 |  |
| 2026-12-16 03:12:54 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.054 |  |
| 2026-12-16 03:03:17 | Rathnapura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.057 |  |
| 2026-12-16 03:04:22 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.060 |  |
| 2026-12-16 03:01:52 | Moragaswewa (Deduru Oya) | 3.05 | 🟢 Normal | -0.080 |  |
| 2026-12-16 03:07:17 | Ellagawa (Kalu Ganga) | 7.02 | 🟢 Normal | -0.083 |  |
| 2026-12-16 03:04:34 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)