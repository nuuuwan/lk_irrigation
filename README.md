# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_13:18:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,178 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Padiyathalawa — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 13:18:40 | Baddegama (Gin Ganga) | 2.02 | 🟢 Normal | -0.034 |  |
| 2026-12-25 13:17:41 | Thalgahagoda (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:17:09 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.016 |  |
| 2026-12-25 13:13:35 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:12:21 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.008 |  |
| 2026-12-25 13:09:56 | Padiyathalawa (Maduru Oya) | 4.09 | 🟡 Alert | 0.624 | 🔺 Rising |
| 2026-12-25 13:08:56 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:08:47 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-25 13:08:40 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.009 |  |
| 2026-12-25 13:08:31 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:08:21 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-25 13:08:15 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:08:14 | Panadugama (Nilwala Ganga) | 3.91 | 🟢 Normal | -0.060 |  |
| 2026-12-25 13:06:47 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 13:06:46 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:06:40 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:06:39 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-25 13:04:41 | Nakkala (Kumbukkan Oya) | 1.82 | 🟢 Normal | -0.113 |  |
| 2026-12-25 13:04:27 | Rathnapura (Kalu Ganga) | 1.07 | 🟢 Normal | -0.062 |  |
| 2026-12-25 13:03:58 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 13:03:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.70 | 🟢 Normal | -0.057 |  |
| 2026-12-25 13:03:53 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:03:47 | Manampitiya (Mahaweli Ganga) | 3.68 | 🟡 Alert | 0.140 | 🔺 Rising |
| 2026-12-25 13:03:23 | Thaldena (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.040 |  |
| 2026-12-25 13:02:58 | Weraganthota (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.339 | 🔺 Rising |
| 2026-12-25 13:02:50 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:50 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:44 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-25 13:02:44 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:39 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-25 13:02:35 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-25 13:02:26 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:17 | Moragaswewa (Deduru Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 13:02:11 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.077 |  |
| 2026-12-25 13:01:37 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:01:32 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:00:33 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.212 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 13:09:56 | Padiyathalawa (Maduru Oya) | 4.09 | 🟡 Alert | 0.624 | 🔺 Rising |
| 2026-12-25 13:03:47 | Manampitiya (Mahaweli Ganga) | 3.68 | 🟡 Alert | 0.140 | 🔺 Rising |
| 2026-12-25 13:02:58 | Weraganthota (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.339 | 🔺 Rising |
| 2026-12-25 13:02:35 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-25 13:08:47 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-25 13:08:21 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-25 13:06:47 | Horowpothana (Yan Oya) | 2.23 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 13:03:58 | Thawalama (Gin Ganga) | 1.56 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 13:02:17 | Moragaswewa (Deduru Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 13:02:50 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:01:37 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:26 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:13:35 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:44 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:01:32 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:02:50 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:06:46 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:08:56 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:03:53 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:06:40 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 12:00:37 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:08:31 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:08:15 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:17:41 | Thalgahagoda (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-25 13:12:21 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.008 |  |
| 2026-12-25 13:08:40 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | -0.009 |  |
| 2026-12-25 13:02:39 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2026-12-25 13:02:44 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-25 13:17:09 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | -0.016 |  |
| 2026-12-25 13:06:39 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.021 |  |
| 2026-12-25 13:18:40 | Baddegama (Gin Ganga) | 2.02 | 🟢 Normal | -0.034 |  |
| 2026-12-25 13:03:23 | Thaldena (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.040 |  |
| 2026-12-25 13:03:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.70 | 🟢 Normal | -0.057 |  |
| 2026-12-25 13:08:14 | Panadugama (Nilwala Ganga) | 3.91 | 🟢 Normal | -0.060 |  |
| 2026-12-25 13:04:27 | Rathnapura (Kalu Ganga) | 1.07 | 🟢 Normal | -0.062 |  |
| 2026-12-25 13:02:11 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.077 |  |
| 2026-12-25 13:04:41 | Nakkala (Kumbukkan Oya) | 1.82 | 🟢 Normal | -0.113 |  |
| 2026-12-25 13:00:33 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | -0.212 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)