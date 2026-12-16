# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_07:03:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,858 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 07:03:27 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:19 | Ellagawa (Kalu Ganga) | 6.70 | 🟢 Normal | -0.089 |  |
| 2026-12-16 07:03:10 | Deraniyagala (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:09 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | -0.060 |  |
| 2026-12-16 07:03:07 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:04 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:57 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:49 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:47 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:41 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:40 | Moragaswewa (Deduru Oya) | 2.69 | 🟢 Normal | -0.060 |  |
| 2026-12-16 07:01:30 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:14 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:13 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:59 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | -0.005 |  |
| 2026-12-16 07:00:39 | Weraganthota (Mahaweli Ganga) | -0.89 | 🟢 Normal | -0.054 |  |
| 2026-12-16 07:00:39 | Putupaula (Kalu Ganga) | 1.51 | 🟢 Normal | -0.031 |  |
| 2026-12-16 07:00:27 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:14 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:08 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.022 |  |
| 2026-12-16 06:59:56 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 06:39:43 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 05:00:40 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.000 |  |
| 2026-12-16 06:04:33 | Katharagama (Menik Ganga) | 0.13 | 🟢 Normal | 0.135 | 🔺 Rising |
| 2026-12-16 06:04:21 | Panadugama (Nilwala Ganga) | 4.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 07:01:57 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:04 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:14 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:07 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:41 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 06:00:20 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:14 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 06:03:00 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:10 | Deraniyagala (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-16 06:07:01 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:13 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:27 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:49 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:47 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:27 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:30 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:59 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | -0.005 |  |
| 2026-12-16 06:03:38 | Peradeniya (Mahaweli Ganga) | 3.31 | 🟢 Normal | -0.010 |  |
| 2026-12-16 06:02:19 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-16 06:04:21 | Holombuwa (Kelani Ganga) | 0.83 | 🟢 Normal | -0.011 |  |
| 2026-12-16 06:01:59 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | -0.011 |  |
| 2026-12-16 06:01:13 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.011 |  |
| 2026-12-16 06:09:02 | Badalgama (Maha Oya) | 3.27 | 🟢 Normal | -0.019 |  |
| 2026-12-16 06:03:45 | Giriulla (Maha Oya) | 2.12 | 🟢 Normal | -0.019 |  |
| 2026-12-16 07:00:08 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.022 |  |
| 2026-12-16 06:05:16 | Magura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.022 |  |
| 2026-12-16 07:00:39 | Putupaula (Kalu Ganga) | 1.51 | 🟢 Normal | -0.031 |  |
| 2026-12-16 06:10:08 | Hanwella (Kelani Ganga) | 3.05 | 🟢 Normal | -0.039 |  |
| 2026-12-16 07:00:39 | Weraganthota (Mahaweli Ganga) | -0.89 | 🟢 Normal | -0.054 |  |
| 2026-12-16 07:01:40 | Moragaswewa (Deduru Oya) | 2.69 | 🟢 Normal | -0.060 |  |
| 2026-12-16 07:03:09 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | -0.060 |  |
| 2026-12-16 06:02:57 | Glencourse (Kelani Ganga) | 10.93 | 🟢 Normal | -0.070 |  |
| 2026-12-16 06:00:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | -0.071 |  |
| 2026-12-16 06:03:04 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | -0.082 |  |
| 2026-12-16 07:03:19 | Ellagawa (Kalu Ganga) | 6.70 | 🟢 Normal | -0.089 |  |
| 2026-12-16 06:00:11 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | -0.222 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)