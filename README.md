# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_05:32:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,931 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 05:32:13 | Magura (Kalu Ganga) | 3.99 | 🟢 Normal | -0.408 |  |
| 2026-12-05 05:22:14 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 2.819 | 🔺 Rising |
| 2026-12-05 05:11:39 | Magura (Kalu Ganga) | 4.13 | 🟡 Alert | -0.408 |  |
| 2026-12-05 05:11:32 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:11:03 | Baddegama (Gin Ganga) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:11:02 | Baddegama (Gin Ganga) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:09:48 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | -0.032 |  |
| 2026-12-05 05:08:32 | Horowpothana (Yan Oya) | 3.38 | 🟢 Normal | -0.036 |  |
| 2026-12-05 05:07:40 | Manampitiya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.010 |  |
| 2026-12-05 05:06:47 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-05 05:05:40 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:05:31 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 05:04:41 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 05:04:25 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.012 |  |
| 2026-12-05 05:04:24 | Hanwella (Kelani Ganga) | 1.97 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:04:23 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | -0.983 |  |
| 2026-12-05 05:04:06 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -36.000 |  |
| 2026-12-05 05:04:05 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | -36.000 |  |
| 2026-12-05 05:03:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | 1.089 | 🔺 Rising |
| 2026-12-05 05:03:34 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 05:03:27 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | -0.085 |  |
| 2026-12-05 05:03:10 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | -0.021 |  |
| 2026-12-05 05:02:29 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:02:21 | Ellagawa (Kalu Ganga) | 5.69 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:02:20 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | -0.089 |  |
| 2026-12-05 05:02:08 | Thawalama (Gin Ganga) | 2.94 | 🟢 Normal | -0.222 |  |
| 2026-12-05 05:01:26 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.065 |  |
| 2026-12-05 05:01:07 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.098 |  |
| 2026-12-05 05:00:57 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 2.819 | 🔺 Rising |
| 2026-12-05 05:00:29 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:00:15 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:00:11 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:00:06 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 05:22:14 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 2.819 | 🔺 Rising |
| 2026-12-05 05:03:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.06 | 🟡 Alert | 1.089 | 🔺 Rising |
| 2026-12-05 04:19:49 | Panadugama (Nilwala Ganga) | 5.13 | 🟡 Alert | -0.038 |  |
| 2026-12-05 04:04:49 | Padiyathalawa (Maduru Oya) | 2.40 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 05:03:34 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-05 05:04:41 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 05:05:31 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 03:06:13 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 05:00:29 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:00:15 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:02:29 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:04:24 | Hanwella (Kelani Ganga) | 1.97 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:02:21 | Ellagawa (Kalu Ganga) | 5.69 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:11:03 | Baddegama (Gin Ganga) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:00:11 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:05:40 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-05 05:11:32 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-05 04:48:06 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.006 |  |
| 2026-12-05 04:30:46 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.007 |  |
| 2026-12-05 05:07:40 | Manampitiya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.010 |  |
| 2026-12-05 05:06:47 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-05 05:04:25 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.012 |  |
| 2026-12-05 05:00:06 | Siyambalanduwa (Heda Oya) | 1.22 | 🟢 Normal | -0.021 |  |
| 2026-12-05 05:03:10 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | -0.021 |  |
| 2026-12-05 05:09:48 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | -0.032 |  |
| 2026-12-05 05:08:32 | Horowpothana (Yan Oya) | 3.38 | 🟢 Normal | -0.036 |  |
| 2026-12-05 04:07:34 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.039 |  |
| 2026-12-05 05:01:26 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.065 |  |
| 2026-12-05 04:02:17 | Dunamale (Aththanagalu Oya) | 2.15 | 🟢 Normal | -0.080 |  |
| 2026-12-05 05:03:27 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | -0.085 |  |
| 2026-12-05 05:02:20 | Moragaswewa (Deduru Oya) | 2.40 | 🟢 Normal | -0.089 |  |
| 2026-12-05 05:01:07 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.098 |  |
| 2026-12-05 05:02:08 | Thawalama (Gin Ganga) | 2.94 | 🟢 Normal | -0.222 |  |
| 2026-12-05 05:32:13 | Magura (Kalu Ganga) | 3.99 | 🟢 Normal | -0.408 |  |
| 2026-12-05 05:04:23 | Badalgama (Maha Oya) | 2.78 | 🟢 Normal | -0.983 |  |
| 2026-12-05 05:04:06 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)