# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_00:17:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,767 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 00:17:03 | Panadugama (Nilwala Ganga) | 5.26 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-05 00:16:00 | Pitabeddara (Nilwala Ganga) | 1.67 | 🟢 Normal | -0.027 |  |
| 2026-12-05 00:13:35 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.027 |  |
| 2026-12-05 00:10:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.12 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-05 00:09:48 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 00:08:23 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 00:07:57 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-05 00:06:38 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.147 |  |
| 2026-12-05 00:06:28 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 00:06:24 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:05:59 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-05 00:05:39 | Magura (Kalu Ganga) | 4.50 | 🟡 Alert | -0.034 |  |
| 2026-12-05 00:05:26 | Putupaula (Kalu Ganga) | 1.29 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-05 00:05:13 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-05 00:05:06 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:04:45 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.050 |  |
| 2026-12-05 00:04:24 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:04:04 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.047 |  |
| 2026-12-05 00:03:53 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:03:35 | Yaka Wewa (Ma Oya) | 0.80 | 🟢 Normal | -0.030 |  |
| 2026-12-05 00:03:26 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:03:22 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-05 00:03:09 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 00:03:04 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | 8.182 | 🔺 Rising |
| 2026-12-05 00:02:58 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:02:58 | Glencourse (Kelani Ganga) | 10.10 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-05 00:02:50 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:02:41 | Thaldena (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.092 |  |
| 2026-12-05 00:02:38 | Thawalama (Gin Ganga) | 3.41 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-05 00:02:13 | Badalgama (Maha Oya) | 2.85 | 🟢 Normal | -0.021 |  |
| 2026-12-05 00:02:12 | Dunamale (Aththanagalu Oya) | 2.24 | 🟢 Normal | -0.047 |  |
| 2026-12-05 00:01:36 | Siyambalanduwa (Heda Oya) | 0.74 | 🟢 Normal | 8.182 | 🔺 Rising |
| 2026-12-05 00:01:29 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:01:20 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | -0.023 |  |
| 2026-12-05 00:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:01:09 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-05 00:01:05 | Horowpothana (Yan Oya) | 3.54 | 🟢 Normal | -0.050 |  |
| 2026-12-05 00:00:26 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 00:10:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.12 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-05 00:17:03 | Panadugama (Nilwala Ganga) | 5.26 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-05 00:01:09 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-05 00:05:39 | Magura (Kalu Ganga) | 4.50 | 🟡 Alert | -0.034 |  |
| 2026-12-05 00:03:04 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | 8.182 | 🔺 Rising |
| 2026-12-05 00:02:38 | Thawalama (Gin Ganga) | 3.41 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 00:05:13 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-05 00:02:58 | Glencourse (Kelani Ganga) | 10.10 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-04 20:15:26 | Baddegama (Gin Ganga) | 2.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-05 00:05:26 | Putupaula (Kalu Ganga) | 1.29 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-05 00:07:57 | Ellagawa (Kalu Ganga) | 5.50 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-05 00:03:09 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 00:06:28 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 00:09:48 | Hanwella (Kelani Ganga) | 1.99 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 00:08:23 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 00:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:03:53 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:00:26 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:02:58 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:04:24 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:03:26 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:05:06 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:06:24 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-05 00:03:22 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-05 00:05:59 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-05 00:02:13 | Badalgama (Maha Oya) | 2.85 | 🟢 Normal | -0.021 |  |
| 2026-12-05 00:01:20 | Giriulla (Maha Oya) | 1.54 | 🟢 Normal | -0.023 |  |
| 2026-12-05 00:16:00 | Pitabeddara (Nilwala Ganga) | 1.67 | 🟢 Normal | -0.027 |  |
| 2026-12-05 00:13:35 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.027 |  |
| 2026-12-05 00:03:35 | Yaka Wewa (Ma Oya) | 0.80 | 🟢 Normal | -0.030 |  |
| 2026-12-05 00:02:12 | Dunamale (Aththanagalu Oya) | 2.24 | 🟢 Normal | -0.047 |  |
| 2026-12-05 00:04:04 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.047 |  |
| 2026-12-05 00:04:45 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.050 |  |
| 2026-12-05 00:01:05 | Horowpothana (Yan Oya) | 3.54 | 🟢 Normal | -0.050 |  |
| 2026-12-05 00:02:41 | Thaldena (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.092 |  |
| 2026-12-05 00:06:38 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.147 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)