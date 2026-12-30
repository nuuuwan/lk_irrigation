# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_02:21:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,130 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **29** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 02:21:42 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-31 02:07:29 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 2.880 | 🔺 Rising |
| 2026-12-31 02:07:02 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.018 |  |
| 2026-12-31 02:06:47 | Siyambalanduwa (Heda Oya) | 1.71 | 🟢 Normal | -0.019 |  |
| 2026-12-31 02:06:14 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | 2.880 | 🔺 Rising |
| 2026-12-31 02:06:13 | Rathnapura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.097 |  |
| 2026-12-31 02:05:24 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:04:46 | Katharagama (Menik Ganga) | 0.48 | 🟢 Normal | 2.880 | 🔺 Rising |
| 2026-12-31 02:04:36 | Kithulgala (Kelani Ganga) | 1.20 | 🟢 Normal | -0.321 |  |
| 2026-12-31 02:04:26 | Thawalama (Gin Ganga) | 2.17 | 🟢 Normal | -0.080 |  |
| 2026-12-31 02:03:44 | Wellawaya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:03:43 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:03:14 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | -0.020 |  |
| 2026-12-31 02:02:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.50 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-31 02:02:54 | Dunamale (Aththanagalu Oya) | 1.11 | 🟢 Normal | -0.034 |  |
| 2026-12-31 02:02:42 | Glencourse (Kelani Ganga) | 9.55 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-31 02:02:20 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:02:09 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:01:50 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:01:47 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | -0.061 |  |
| 2026-12-31 02:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-31 02:01:36 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.030 |  |
| 2026-12-31 02:01:33 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:01:28 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | -0.010 |  |
| 2026-12-31 02:01:28 | Thanamalwila (Kirindi Oya) | 1.73 | 🟢 Normal | -0.040 |  |
| 2026-12-31 02:01:15 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 02:01:14 | Magura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-31 02:01:08 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-31 02:01:02 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 01:19:29 | Moraketiya (Walawe Ganga) | 3.18 | 🟡 Alert | 0.017 | 🔺 Rising |
| 2026-12-31 02:01:47 | Manampitiya (Mahaweli Ganga) | 3.40 | 🟡 Alert | -0.061 |  |
| 2026-12-31 02:07:29 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 2.880 | 🔺 Rising |
| 2026-12-31 02:21:42 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.108 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-31 01:04:36 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-31 02:02:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.50 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-31 02:01:08 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-31 02:02:42 | Glencourse (Kelani Ganga) | 9.55 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-31 02:01:14 | Magura (Kalu Ganga) | 2.33 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-31 02:01:15 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 02:03:44 | Wellawaya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:01:33 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:01:50 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:02:20 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 01:20:48 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:02:09 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:03:43 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:01:02 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-31 02:05:24 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 00:07:49 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-31 02:01:28 | Thalgahagoda (Nilwala Ganga) | 0.51 | 🟢 Normal | -0.010 |  |
| 2026-12-31 02:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-31 02:07:02 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | -0.018 |  |
| 2026-12-31 02:06:47 | Siyambalanduwa (Heda Oya) | 1.71 | 🟢 Normal | -0.019 |  |
| 2026-12-31 01:05:24 | Thaldena (Mahaweli Ganga) | 1.11 | 🟢 Normal | -0.019 |  |
| 2026-12-31 01:03:11 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | -0.020 |  |
| 2026-12-31 02:03:14 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | -0.020 |  |
| 2026-12-31 01:01:14 | Giriulla (Maha Oya) | 1.19 | 🟢 Normal | -0.020 |  |
| 2026-12-31 01:02:27 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-31 01:04:16 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.030 |  |
| 2026-12-31 02:01:36 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | -0.030 |  |
| 2026-12-31 02:02:54 | Dunamale (Aththanagalu Oya) | 1.11 | 🟢 Normal | -0.034 |  |
| 2026-12-31 02:01:28 | Thanamalwila (Kirindi Oya) | 1.73 | 🟢 Normal | -0.040 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-31 02:04:26 | Thawalama (Gin Ganga) | 2.17 | 🟢 Normal | -0.080 |  |
| 2026-12-31 02:06:13 | Rathnapura (Kalu Ganga) | 2.32 | 🟢 Normal | -0.097 |  |
| 2026-12-31 02:04:36 | Kithulgala (Kelani Ganga) | 1.20 | 🟢 Normal | -0.321 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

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

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)