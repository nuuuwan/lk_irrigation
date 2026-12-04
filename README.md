# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_07:28:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,125 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 07:28:10 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | -0.014 |  |
| 2026-12-04 07:21:37 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:12:28 | Thanthirimale (Malwathu Oya) | 2.03 | 🟢 Normal | -0.022 |  |
| 2026-12-04 07:09:57 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.056 |  |
| 2026-12-04 07:09:41 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-04 07:08:41 | Magura (Kalu Ganga) | 5.49 | 🟡 Alert | -0.009 |  |
| 2026-12-04 07:08:09 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | -0.019 |  |
| 2026-12-04 07:08:00 | Moraketiya (Walawe Ganga) | 1.68 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-04 07:06:46 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:06:46 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-04 07:06:18 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | -0.019 |  |
| 2026-12-04 07:05:36 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 07:05:27 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | -0.104 |  |
| 2026-12-04 07:05:19 | Rathnapura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.057 |  |
| 2026-12-04 07:04:37 | Manampitiya (Mahaweli Ganga) | 2.43 | 🟢 Normal | -0.060 |  |
| 2026-12-04 07:04:25 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.151 |  |
| 2026-12-04 07:04:23 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | -0.030 |  |
| 2026-12-04 07:04:08 | Hanwella (Kelani Ganga) | 2.84 | 🟢 Normal | -0.065 |  |
| 2026-12-04 07:03:57 | Kithulgala (Kelani Ganga) | 1.99 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-04 07:03:36 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:03:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.28 | 🟡 Alert | 0.060 | 🔺 Rising |
| 2026-12-04 07:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 07:03:19 | Pitabeddara (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.364 |  |
| 2026-12-04 07:03:11 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | -0.011 |  |
| 2026-12-04 07:02:56 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:02:49 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | -0.123 |  |
| 2026-12-04 07:02:31 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:02:27 | Ellagawa (Kalu Ganga) | 5.74 | 🟢 Normal | -0.011 |  |
| 2026-12-04 07:02:06 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-04 07:01:46 | Baddegama (Gin Ganga) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:01:41 | Giriulla (Maha Oya) | 2.03 | 🟢 Normal | -0.051 |  |
| 2026-12-04 07:01:38 | Moragaswewa (Deduru Oya) | 1.71 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-04 07:01:36 | Peradeniya (Mahaweli Ganga) | 2.36 | 🟢 Normal | -0.021 |  |
| 2026-12-04 07:01:36 | Dunamale (Aththanagalu Oya) | 3.00 | 🟢 Normal | -0.055 |  |
| 2026-12-04 07:01:24 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-04 07:01:16 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 07:01:09 | Galgamuwa (Mee Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:01:04 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.041 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 07:03:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.28 | 🟡 Alert | 0.060 | 🔺 Rising |
| 2026-12-04 07:05:36 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 07:08:41 | Magura (Kalu Ganga) | 5.49 | 🟡 Alert | -0.009 |  |
| 2026-12-04 07:28:10 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | -0.014 |  |
| 2026-12-04 07:03:57 | Kithulgala (Kelani Ganga) | 1.99 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-04 07:08:00 | Moraketiya (Walawe Ganga) | 1.68 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-04 07:01:16 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 07:02:06 | Glencourse (Kelani Ganga) | 10.63 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-04 07:01:38 | Moragaswewa (Deduru Oya) | 1.71 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-04 07:06:46 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-04 07:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 07:02:31 | Yaka Wewa (Ma Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:01:09 | Galgamuwa (Mee Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:03:36 | Norwood (Kelani Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:01:46 | Baddegama (Gin Ganga) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:06:46 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:02:56 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-04 07:21:37 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-04 06:07:20 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.005 |  |
| 2026-12-04 07:09:41 | Urawa (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-04 07:01:24 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-04 07:03:11 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | -0.011 |  |
| 2026-12-04 07:02:27 | Ellagawa (Kalu Ganga) | 5.74 | 🟢 Normal | -0.011 |  |
| 2026-12-04 07:06:18 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | -0.019 |  |
| 2026-12-04 07:08:09 | Badalgama (Maha Oya) | 3.29 | 🟢 Normal | -0.019 |  |
| 2026-12-04 07:01:36 | Peradeniya (Mahaweli Ganga) | 2.36 | 🟢 Normal | -0.021 |  |
| 2026-12-04 07:12:28 | Thanthirimale (Malwathu Oya) | 2.03 | 🟢 Normal | -0.022 |  |
| 2026-12-04 07:04:23 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | -0.030 |  |
| 2026-12-04 07:01:04 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.041 |  |
| 2026-12-04 07:01:41 | Giriulla (Maha Oya) | 2.03 | 🟢 Normal | -0.051 |  |
| 2026-12-04 07:01:36 | Dunamale (Aththanagalu Oya) | 3.00 | 🟢 Normal | -0.055 |  |
| 2026-12-04 07:09:57 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.056 |  |
| 2026-12-04 07:05:19 | Rathnapura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.057 |  |
| 2026-12-04 07:04:37 | Manampitiya (Mahaweli Ganga) | 2.43 | 🟢 Normal | -0.060 |  |
| 2026-12-04 07:04:08 | Hanwella (Kelani Ganga) | 2.84 | 🟢 Normal | -0.065 |  |
| 2026-12-04 07:05:27 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | -0.104 |  |
| 2026-12-04 07:02:49 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | -0.123 |  |
| 2026-12-04 07:04:25 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.151 |  |
| 2026-12-04 07:03:19 | Pitabeddara (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.364 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)