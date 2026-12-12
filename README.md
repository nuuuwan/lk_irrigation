# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_11:05:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,423 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 11:05:38 | Ellagawa (Kalu Ganga) | 4.85 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:05:32 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.049 |  |
| 2026-12-12 11:04:40 | Katharagama (Menik Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:04:39 | Siyambalanduwa (Heda Oya) | 2.02 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-12 11:04:29 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | -0.013 |  |
| 2026-12-12 11:04:16 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:04:13 | Manampitiya (Mahaweli Ganga) | 3.22 | 🟡 Alert | 0.000 |  |
| 2026-12-12 11:03:40 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-12 11:03:38 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-12 11:03:36 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-12 11:03:35 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:03:22 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:03:21 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-12 11:03:14 | Moragaswewa (Deduru Oya) | 1.54 | 🟢 Normal | -0.023 |  |
| 2026-12-12 11:03:04 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | -0.010 |  |
| 2026-12-12 11:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.23 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-12 11:02:52 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-12 11:02:46 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | -0.011 |  |
| 2026-12-12 11:02:36 | Wellawaya (Kirindi Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:02:20 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-12 11:01:58 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 11:01:57 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-12 11:01:32 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:01:21 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-12 11:00:07 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-12 10:19:06 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.016 |  |
| 2026-12-12 10:17:52 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 10:17:27 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | -0.013 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 11:04:13 | Manampitiya (Mahaweli Ganga) | 3.22 | 🟡 Alert | 0.000 |  |
| 2026-12-12 10:03:17 | Thanthirimale (Malwathu Oya) | 6.55 | 🟡 Alert | -0.049 |  |
| 2026-12-12 11:01:21 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-12 11:03:40 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-12 11:03:36 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-12 11:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.23 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-12 10:12:44 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-12 11:00:07 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-12 11:04:39 | Siyambalanduwa (Heda Oya) | 2.02 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-12 10:01:44 | Glencourse (Kelani Ganga) | 9.88 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-12 10:11:00 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-12 11:01:58 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 11:02:36 | Wellawaya (Kirindi Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-12 10:01:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 10:03:48 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:03:22 | Hanwella (Kelani Ganga) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:05:38 | Ellagawa (Kalu Ganga) | 4.85 | 🟢 Normal | 0.000 |  |
| 2026-12-12 10:05:55 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:03:35 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 10:12:14 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:04:16 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:04:40 | Katharagama (Menik Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-12 10:17:52 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 11:01:32 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 10:05:57 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 10:13:34 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-12 11:02:52 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-12 11:01:57 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-12-12 11:03:04 | Weraganthota (Mahaweli Ganga) | -0.33 | 🟢 Normal | -0.010 |  |
| 2026-12-12 11:02:20 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-12 11:03:38 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-12 11:02:46 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | -0.011 |  |
| 2026-12-12 11:03:21 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.011 |  |
| 2026-12-12 11:04:29 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | -0.013 |  |
| 2026-12-12 10:19:06 | Thalgahagoda (Nilwala Ganga) | 0.73 | 🟢 Normal | -0.016 |  |
| 2026-12-12 10:02:41 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-12-12 11:03:14 | Moragaswewa (Deduru Oya) | 1.54 | 🟢 Normal | -0.023 |  |
| 2026-12-12 10:01:17 | Baddegama (Gin Ganga) | 1.27 | 🟢 Normal | -0.042 |  |
| 2026-12-12 11:05:32 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.049 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)