# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_04:29:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,197 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 04:29:25 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:16:33 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-31 04:15:06 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:11:49 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:10:45 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-31 04:10:18 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | -0.011 |  |
| 2026-12-31 04:09:47 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.076 |  |
| 2026-12-31 04:09:47 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.084 |  |
| 2026-12-31 04:08:01 | Siyambalanduwa (Heda Oya) | 1.68 | 🟢 Normal | -0.009 |  |
| 2026-12-31 04:06:36 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-31 04:06:14 | Holombuwa (Kelani Ganga) | 0.47 | 🟢 Normal | -0.011 |  |
| 2026-12-31 04:05:25 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:05:08 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:04:42 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:03:54 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | 0.387 | 🔺 Rising |
| 2026-12-31 04:03:35 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.032 |  |
| 2026-12-31 04:03:07 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | -0.020 |  |
| 2026-12-31 04:02:57 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | -0.003 |  |
| 2026-12-31 04:02:28 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-31 04:02:17 | Glencourse (Kelani Ganga) | 9.53 | 🟢 Normal | -0.020 |  |
| 2026-12-31 04:02:05 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:01:59 | Moraketiya (Walawe Ganga) | 3.17 | 🟡 Alert | -0.010 |  |
| 2026-12-31 04:01:49 | Thanamalwila (Kirindi Oya) | 1.67 | 🟢 Normal | -0.020 |  |
| 2026-12-31 04:01:40 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.020 |  |
| 2026-12-31 04:01:20 | Ellagawa (Kalu Ganga) | 5.67 | 🟢 Normal | -0.040 |  |
| 2026-12-31 04:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-31 04:01:07 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-31 04:01:05 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:00:49 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-31 04:00:31 | Magura (Kalu Ganga) | 2.37 | 🟢 Normal | 0.023 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 03:02:43 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | 0.000 |  |
| 2026-12-31 04:01:59 | Moraketiya (Walawe Ganga) | 3.17 | 🟡 Alert | -0.010 |  |
| 2026-12-31 03:13:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.62 | 🟢 Normal | 2.143 | 🔺 Rising |
| 2026-12-31 03:11:51 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.534 | 🔺 Rising |
| 2026-12-31 04:03:54 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | 0.387 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-31 04:01:07 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-31 04:10:45 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-31 04:16:33 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-31 04:06:36 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-31 04:00:31 | Magura (Kalu Ganga) | 2.37 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-31 03:04:19 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-31 03:04:18 | Wellawaya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:01:05 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:11:49 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:29:25 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:15:06 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:05:25 | Panadugama (Nilwala Ganga) | 3.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:04:42 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 04:02:57 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | -0.003 |  |
| 2026-12-31 04:08:01 | Siyambalanduwa (Heda Oya) | 1.68 | 🟢 Normal | -0.009 |  |
| 2026-12-31 04:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-31 04:02:28 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-31 04:10:18 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | -0.011 |  |
| 2026-12-31 04:06:14 | Holombuwa (Kelani Ganga) | 0.47 | 🟢 Normal | -0.011 |  |
| 2026-12-31 03:12:16 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.014 |  |
| 2026-12-31 04:01:49 | Thanamalwila (Kirindi Oya) | 1.67 | 🟢 Normal | -0.020 |  |
| 2026-12-31 04:01:40 | Peradeniya (Mahaweli Ganga) | 2.02 | 🟢 Normal | -0.020 |  |
| 2026-12-31 04:03:07 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | -0.020 |  |
| 2026-12-31 04:02:17 | Glencourse (Kelani Ganga) | 9.53 | 🟢 Normal | -0.020 |  |
| 2026-12-31 04:00:49 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-31 03:03:04 | Dunamale (Aththanagalu Oya) | 1.08 | 🟢 Normal | -0.030 |  |
| 2026-12-31 04:03:35 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.032 |  |
| 2026-12-31 04:01:20 | Ellagawa (Kalu Ganga) | 5.67 | 🟢 Normal | -0.040 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-31 04:09:47 | Rathnapura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.076 |  |
| 2026-12-31 04:09:47 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.084 |  |
| 2026-12-31 03:06:26 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)