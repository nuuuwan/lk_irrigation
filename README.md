# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_07:03:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,396 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 07:03:37 | Moraketiya (Walawe Ganga) | 3.18 | 🟡 Alert | -0.020 |  |
| 2026-12-30 07:03:36 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-30 07:03:29 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.068 |  |
| 2026-12-30 07:03:28 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 07:03:24 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | 0.550 | 🔺 Rising |
| 2026-12-30 07:02:24 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-30 07:02:23 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.113 |  |
| 2026-12-30 07:02:07 | Wellawaya (Kirindi Oya) | 1.93 | 🟢 Normal | -0.147 |  |
| 2026-12-30 07:01:59 | Weraganthota (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.299 |  |
| 2026-12-30 07:01:48 | Nakkala (Kumbukkan Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:01:47 | Nakkala (Kumbukkan Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 07:01:43 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.034 |  |
| 2026-12-30 07:01:36 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 07:01:36 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-30 07:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.063 |  |
| 2026-12-30 07:01:19 | Kuda Oya (Kirindi Oya) | 2.93 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-30 07:01:13 | Thanamalwila (Kirindi Oya) | 2.85 | 🟢 Normal | 0.296 | 🔺 Rising |
| 2026-12-30 06:38:19 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 07:03:37 | Moraketiya (Walawe Ganga) | 3.18 | 🟡 Alert | -0.020 |  |
| 2026-12-30 07:03:24 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | 0.550 | 🔺 Rising |
| 2026-12-30 06:04:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.61 | 🟢 Normal | 0.405 | 🔺 Rising |
| 2026-12-30 07:01:13 | Thanamalwila (Kirindi Oya) | 2.85 | 🟢 Normal | 0.296 | 🔺 Rising |
| 2026-12-30 06:01:10 | Rathnapura (Kalu Ganga) | 1.95 | 🟢 Normal | 0.292 | 🔺 Rising |
| 2026-12-30 06:07:41 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.260 | 🔺 Rising |
| 2026-12-30 06:02:00 | Hanwella (Kelani Ganga) | 2.20 | 🟢 Normal | 0.175 | 🔺 Rising |
| 2026-12-30 06:06:05 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 06:01:56 | Moragaswewa (Deduru Oya) | 0.96 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-30 07:03:36 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-30 07:02:24 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-30 07:01:19 | Kuda Oya (Kirindi Oya) | 2.93 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-30 07:01:36 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 07:03:28 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 06:01:19 | Thawalama (Gin Ganga) | 1.66 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-30 06:05:29 | Horowpothana (Yan Oya) | 2.63 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-30 06:09:38 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-30 07:01:48 | Nakkala (Kumbukkan Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-30 06:08:32 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 06:06:55 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-30 06:06:55 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-30 06:03:25 | Badalgama (Maha Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-30 06:02:13 | Manampitiya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-29 18:07:48 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-30 06:16:21 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.008 |  |
| 2026-12-30 06:07:34 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | -0.009 |  |
| 2026-12-30 06:38:19 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | -0.010 |  |
| 2026-12-30 06:03:10 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | -0.011 |  |
| 2026-12-30 07:01:36 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-30 07:01:43 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.034 |  |
| 2026-12-30 07:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.35 | 🟢 Normal | -0.063 |  |
| 2026-12-30 07:03:29 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.068 |  |
| 2026-12-30 06:03:08 | Dunamale (Aththanagalu Oya) | 1.83 | 🟢 Normal | -0.098 |  |
| 2026-12-30 07:02:23 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.113 |  |
| 2026-12-30 06:04:28 | Glencourse (Kelani Ganga) | 10.51 | 🟢 Normal | -0.115 |  |
| 2026-12-30 07:02:07 | Wellawaya (Kirindi Oya) | 1.93 | 🟢 Normal | -0.147 |  |
| 2026-12-30 06:01:48 | Thaldena (Mahaweli Ganga) | 1.80 | 🟢 Normal | -0.214 |  |
| 2026-12-30 06:05:28 | Siyambalanduwa (Heda Oya) | 2.86 | 🟢 Normal | -0.246 |  |
| 2026-12-30 07:01:59 | Weraganthota (Mahaweli Ganga) | 0.54 | 🟢 Normal | -0.299 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)