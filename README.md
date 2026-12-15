# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_00:19:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,629 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 00:19:31 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-16 00:18:43 | Ellagawa (Kalu Ganga) | 7.25 | 🟢 Normal | -0.106 |  |
| 2026-12-16 00:16:41 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.097 |  |
| 2026-12-16 00:11:12 | Moraketiya (Walawe Ganga) | 3.02 | 🟡 Alert | -0.014 |  |
| 2026-12-16 00:10:34 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.019 |  |
| 2026-12-16 00:09:45 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:09:13 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:08:57 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.020 |  |
| 2026-12-16 00:06:44 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:32 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:16 | Deraniyagala (Kelani Ganga) | 1.26 | 🟢 Normal | -0.103 |  |
| 2026-12-16 00:06:12 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:02 | Nakkala (Kumbukkan Oya) | 1.41 | 🟢 Normal | -0.009 |  |
| 2026-12-16 00:05:57 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-16 00:05:19 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:05:16 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-16 00:04:55 | Manampitiya (Mahaweli Ganga) | 3.10 | 🟡 Alert | -0.030 |  |
| 2026-12-16 00:04:52 | Dunamale (Aththanagalu Oya) | 2.45 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-16 00:04:41 | Badalgama (Maha Oya) | 3.32 | 🟢 Normal | -0.010 |  |
| 2026-12-16 00:03:57 | Siyambalanduwa (Heda Oya) | 1.19 | 🟢 Normal | -0.019 |  |
| 2026-12-16 00:03:55 | Rathnapura (Kalu Ganga) | 2.72 | 🟢 Normal | -0.039 |  |
| 2026-12-16 00:03:38 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:03:24 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:02:57 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | -0.069 |  |
| 2026-12-16 00:02:55 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.011 |  |
| 2026-12-16 00:02:36 | Panadugama (Nilwala Ganga) | 4.39 | 🟢 Normal | -0.101 |  |
| 2026-12-16 00:02:25 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | -0.010 |  |
| 2026-12-16 00:02:02 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:01:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-16 00:01:36 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-16 00:01:22 | Giriulla (Maha Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:01:07 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-16 00:01:06 | Glencourse (Kelani Ganga) | 11.28 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-16 00:00:44 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-16 00:00:40 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:00:11 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 00:11:12 | Moraketiya (Walawe Ganga) | 3.02 | 🟡 Alert | -0.014 |  |
| 2026-12-16 00:04:55 | Manampitiya (Mahaweli Ganga) | 3.10 | 🟡 Alert | -0.030 |  |
| 2026-12-16 00:00:44 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | 0.128 | 🔺 Rising |
| 2026-12-16 00:01:06 | Glencourse (Kelani Ganga) | 11.28 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-16 00:04:52 | Dunamale (Aththanagalu Oya) | 2.45 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-16 00:01:36 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-16 00:05:57 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-16 00:05:16 | Hanwella (Kelani Ganga) | 2.98 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 22:05:55 | Putupaula (Kalu Ganga) | 1.25 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-16 00:01:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.42 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-16 00:19:31 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-16 00:09:45 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:02:02 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:05:19 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:01:22 | Giriulla (Maha Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:00:11 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:44 | Thaldena (Mahaweli Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:03:24 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:03:38 | Urawa (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:32 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:12 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-16 00:06:02 | Nakkala (Kumbukkan Oya) | 1.41 | 🟢 Normal | -0.009 |  |
| 2026-12-16 00:02:25 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | -0.010 |  |
| 2026-12-16 00:04:41 | Badalgama (Maha Oya) | 3.32 | 🟢 Normal | -0.010 |  |
| 2026-12-16 00:01:07 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-16 00:02:55 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.011 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-16 00:10:34 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.019 |  |
| 2026-12-16 00:03:57 | Siyambalanduwa (Heda Oya) | 1.19 | 🟢 Normal | -0.019 |  |
| 2026-12-16 00:08:57 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | -0.020 |  |
| 2026-12-16 00:03:55 | Rathnapura (Kalu Ganga) | 2.72 | 🟢 Normal | -0.039 |  |
| 2026-12-15 23:01:42 | Moragaswewa (Deduru Oya) | 3.27 | 🟢 Normal | -0.040 |  |
| 2026-12-16 00:02:57 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | -0.069 |  |
| 2026-12-16 00:16:41 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.097 |  |
| 2026-12-16 00:02:36 | Panadugama (Nilwala Ganga) | 4.39 | 🟢 Normal | -0.101 |  |
| 2026-12-16 00:06:16 | Deraniyagala (Kelani Ganga) | 1.26 | 🟢 Normal | -0.103 |  |
| 2026-12-16 00:18:43 | Ellagawa (Kalu Ganga) | 7.25 | 🟢 Normal | -0.106 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)