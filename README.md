# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_10:03:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,517 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 10:03:42 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:03:38 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-30 10:03:31 | Hanwella (Kelani Ganga) | 2.08 | 🟢 Normal | -0.040 |  |
| 2026-12-30 10:03:21 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 10:03:13 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 10:02:59 | Baddegama (Gin Ganga) | 1.51 | 🟢 Normal | -0.022 |  |
| 2026-12-30 10:02:47 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.077 |  |
| 2026-12-30 10:02:43 | Horowpothana (Yan Oya) | 2.94 | 🟢 Normal | 0.199 | 🔺 Rising |
| 2026-12-30 10:02:36 | Siyambalanduwa (Heda Oya) | 2.26 | 🟢 Normal | -0.110 |  |
| 2026-12-30 10:02:24 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-30 10:02:22 | Wellawaya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.080 |  |
| 2026-12-30 10:02:13 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | 0.274 | 🔺 Rising |
| 2026-12-30 10:01:44 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:01:26 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:01:21 | Kuda Oya (Kirindi Oya) | 2.28 | 🟢 Normal | -0.171 |  |
| 2026-12-30 10:01:17 | Thanamalwila (Kirindi Oya) | 2.55 | 🟢 Normal | -0.251 |  |
| 2026-12-30 10:01:12 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-30 10:01:06 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | -0.056 |  |
| 2026-12-30 10:00:57 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:00:40 | Nakkala (Kumbukkan Oya) | 2.18 | 🟢 Normal | -0.061 |  |
| 2026-12-30 09:17:07 | Galgamuwa (Mee Oya) | 0.71 | 🟢 Normal | -0.009 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 10:02:13 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | 0.274 | 🔺 Rising |
| 2026-12-30 10:03:13 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 10:02:43 | Horowpothana (Yan Oya) | 2.94 | 🟢 Normal | 0.199 | 🔺 Rising |
| 2026-12-30 09:05:41 | Rathnapura (Kalu Ganga) | 2.55 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-30 10:01:12 | Weraganthota (Mahaweli Ganga) | 0.80 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-30 09:03:19 | Giriulla (Maha Oya) | 2.23 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-30 10:03:21 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 09:08:48 | Thanthirimale (Malwathu Oya) | 1.67 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-30 10:00:57 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:00:40 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-30 08:05:11 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:01:44 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:01:40 | Ellagawa (Kalu Ganga) | 5.02 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:01:26 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:06:30 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-30 10:03:42 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:05:43 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:01:44 | Thalgahagoda (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:03:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | 0.000 |  |
| 2026-12-30 09:17:07 | Galgamuwa (Mee Oya) | 0.71 | 🟢 Normal | -0.009 |  |
| 2026-12-30 09:04:42 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-30 10:02:24 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-30 10:03:38 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-30 09:04:25 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.020 |  |
| 2026-12-30 10:02:59 | Baddegama (Gin Ganga) | 1.51 | 🟢 Normal | -0.022 |  |
| 2026-12-30 09:03:07 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | -0.024 |  |
| 2026-12-30 09:04:45 | Magura (Kalu Ganga) | 1.76 | 🟢 Normal | -0.037 |  |
| 2026-12-30 09:08:46 | Glencourse (Kelani Ganga) | 10.37 | 🟢 Normal | -0.039 |  |
| 2026-12-30 10:03:31 | Hanwella (Kelani Ganga) | 2.08 | 🟢 Normal | -0.040 |  |
| 2026-12-30 09:02:53 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | -0.051 |  |
| 2026-12-30 10:01:06 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | -0.056 |  |
| 2026-12-30 10:00:40 | Nakkala (Kumbukkan Oya) | 2.18 | 🟢 Normal | -0.061 |  |
| 2026-12-30 10:02:47 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.077 |  |
| 2026-12-30 10:02:22 | Wellawaya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.080 |  |
| 2026-12-30 09:01:32 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.094 |  |
| 2026-12-30 10:02:36 | Siyambalanduwa (Heda Oya) | 2.26 | 🟢 Normal | -0.110 |  |
| 2026-12-30 09:01:12 | Peradeniya (Mahaweli Ganga) | 2.61 | 🟢 Normal | -0.126 |  |
| 2026-12-30 10:01:21 | Kuda Oya (Kirindi Oya) | 2.28 | 🟢 Normal | -0.171 |  |
| 2026-12-30 10:01:17 | Thanamalwila (Kirindi Oya) | 2.55 | 🟢 Normal | -0.251 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)