# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_22:22:16-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,996 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 22:22:16 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:16:22 | Horowpothana (Yan Oya) | 3.15 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-30 22:12:14 | Padiyathalawa (Maduru Oya) | 1.48 | 🟢 Normal | -0.018 |  |
| 2026-12-30 22:11:24 | Magura (Kalu Ganga) | 2.22 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-30 22:10:39 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:09:53 | Rathnapura (Kalu Ganga) | 2.73 | 🟢 Normal | -0.039 |  |
| 2026-12-30 22:09:12 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | 0.159 | 🔺 Rising |
| 2026-12-30 22:05:44 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.029 |  |
| 2026-12-30 22:05:43 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-30 22:05:24 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | -0.019 |  |
| 2026-12-30 22:03:51 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.032 |  |
| 2026-12-30 22:03:39 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:03:38 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:03:37 | Badalgama (Maha Oya) | 2.57 | 🟢 Normal | -0.049 |  |
| 2026-12-30 22:03:37 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-30 22:03:37 | Thawalama (Gin Ganga) | 2.38 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 22:03:30 | Thaldena (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.033 |  |
| 2026-12-30 22:03:04 | Siyambalanduwa (Heda Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-30 22:02:52 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.031 |  |
| 2026-12-30 22:02:41 | Moraketiya (Walawe Ganga) | 3.26 | 🟡 Alert | -0.082 |  |
| 2026-12-30 22:02:34 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:02:28 | Norwood (Kelani Ganga) | 1.04 | 🟢 Normal | -0.032 |  |
| 2026-12-30 22:02:10 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-30 22:01:52 | Katharagama (Menik Ganga) | 0.62 | 🟢 Normal | -0.223 |  |
| 2026-12-30 22:01:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:01:29 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:01:14 | Thanamalwila (Kirindi Oya) | 1.86 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 22:01:13 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.030 |  |
| 2026-12-30 22:01:11 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-30 22:00:56 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 22:00:47 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.051 |  |
| 2026-12-30 22:00:39 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:00:37 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-30 22:00:35 | Pitabeddara (Nilwala Ganga) | 0.92 | 🟢 Normal | 108.000 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 22:03:51 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.032 |  |
| 2026-12-30 22:02:41 | Moraketiya (Walawe Ganga) | 3.26 | 🟡 Alert | -0.082 |  |
| 2026-12-30 22:00:37 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 108.000 | 🔺 Rising |
| 2026-12-30 22:09:12 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | 0.159 | 🔺 Rising |
| 2026-12-30 22:02:10 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-30 22:05:43 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-30 22:01:11 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-30 22:01:14 | Thanamalwila (Kirindi Oya) | 1.86 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 22:00:56 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 22:03:37 | Thawalama (Gin Ganga) | 2.38 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 22:11:24 | Magura (Kalu Ganga) | 2.22 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-30 22:16:22 | Horowpothana (Yan Oya) | 3.15 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-30 22:02:34 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-30 19:03:13 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:10:39 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:01:29 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:03:39 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:22:16 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:03:38 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-30 22:01:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:06:02 | Panadugama (Nilwala Ganga) | 3.14 | 🟢 Normal | -0.009 |  |
| 2026-12-30 22:03:37 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-30 21:04:17 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | -0.014 |  |
| 2026-12-30 22:12:14 | Padiyathalawa (Maduru Oya) | 1.48 | 🟢 Normal | -0.018 |  |
| 2026-12-30 22:05:24 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | -0.019 |  |
| 2026-12-30 22:03:04 | Siyambalanduwa (Heda Oya) | 1.80 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-30 22:05:44 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.029 |  |
| 2026-12-30 22:01:13 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.030 |  |
| 2026-12-30 22:02:52 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.031 |  |
| 2026-12-30 22:02:28 | Norwood (Kelani Ganga) | 1.04 | 🟢 Normal | -0.032 |  |
| 2026-12-30 22:03:30 | Thaldena (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.033 |  |
| 2026-12-30 21:08:19 | Hanwella (Kelani Ganga) | 1.30 | 🟢 Normal | -0.037 |  |
| 2026-12-30 22:09:53 | Rathnapura (Kalu Ganga) | 2.73 | 🟢 Normal | -0.039 |  |
| 2026-12-30 22:03:37 | Badalgama (Maha Oya) | 2.57 | 🟢 Normal | -0.049 |  |
| 2026-12-30 22:00:47 | Nakkala (Kumbukkan Oya) | 1.74 | 🟢 Normal | -0.051 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-30 22:01:52 | Katharagama (Menik Ganga) | 0.62 | 🟢 Normal | -0.223 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)