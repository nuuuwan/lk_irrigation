# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_18:13:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **338,057 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:13:44 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.021 |  |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 18:08:48 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-09 18:08:04 | Holombuwa (Kelani Ganga) | 1.51 | 🟢 Normal | -0.049 |  |
| 2026-12-09 18:07:01 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -36.000 |  |
| 2026-12-09 18:07:00 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | -36.000 |  |
| 2026-12-09 18:06:59 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | -36.000 |  |
| 2026-12-09 18:06:57 | Dunamale (Aththanagalu Oya) | 2.44 | 🟢 Normal | -0.022 |  |
| 2026-12-09 18:06:42 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | -0.056 |  |
| 2026-12-09 18:05:16 | Thanamalwila (Kirindi Oya) | 1.72 | 🟢 Normal | -0.019 |  |
| 2026-12-09 18:04:38 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-12-09 18:04:35 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | 0.160 | 🔺 Rising |
| 2026-12-09 18:04:14 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:03:31 | Peradeniya (Mahaweli Ganga) | 3.92 | 🟢 Normal | -0.011 |  |
| 2026-12-09 18:03:07 | Giriulla (Maha Oya) | 3.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:03:02 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.049 |  |
| 2026-12-09 18:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.29 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 18:03:01 | Hanwella (Kelani Ganga) | 2.67 | 🟢 Normal | -0.040 |  |
| 2026-12-09 18:03:00 | Katharagama (Menik Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:02:46 | Panadugama (Nilwala Ganga) | 4.38 | 🟢 Normal | -0.021 |  |
| 2026-12-09 18:02:46 | Moragaswewa (Deduru Oya) | 7.03 | 🔴 Major Flood | -0.076 |  |
| 2026-12-09 18:02:33 | Wellawaya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-09 18:02:17 | Badalgama (Maha Oya) | 4.44 | 🟢 Normal | -0.010 |  |
| 2026-12-09 18:02:01 | Ellagawa (Kalu Ganga) | 5.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 18:01:59 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.197 |  |
| 2026-12-09 18:01:51 | Glencourse (Kelani Ganga) | 10.73 | 🟢 Normal | -0.033 |  |
| 2026-12-09 18:01:44 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |
| 2026-12-09 18:01:31 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:01:29 | Nakkala (Kumbukkan Oya) | 3.30 | 🟢 Normal | -0.226 |  |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-09 18:01:20 | Nawalapitiya (Mahaweli Ganga) | 1.55 | 🟢 Normal | -0.020 |  |
| 2026-12-09 18:01:14 | Pitabeddara (Nilwala Ganga) | 1.37 | 🟢 Normal | -0.020 |  |
| 2026-12-09 18:00:56 | Putupaula (Kalu Ganga) | 0.59 | 🟢 Normal | -0.122 |  |
| 2026-12-09 18:00:44 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 18:00:28 | Thaldena (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.177 |  |
| 2026-12-09 18:00:26 | Siyambalanduwa (Heda Oya) | 2.85 | 🟢 Normal | -0.063 |  |
| 2026-12-09 17:59:36 | Horowpothana (Yan Oya) | 7.48 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 18:02:46 | Moragaswewa (Deduru Oya) | 7.03 | 🔴 Major Flood | -0.076 |  |
| 2026-12-09 18:09:04 | Manampitiya (Mahaweli Ganga) | 5.71 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 18:01:23 | Thanthirimale (Malwathu Oya) | 5.26 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-09 17:59:36 | Horowpothana (Yan Oya) | 7.48 | 🟡 Alert | 0.000 |  |
| 2026-12-09 18:00:44 | Thalgahagoda (Nilwala Ganga) | 1.59 | 🟡 Alert | 0.000 |  |
| 2026-12-09 18:02:25 | Galgamuwa (Mee Oya) | 5.18 | 🟡 Alert | -0.118 |  |
| 2026-12-09 18:04:35 | Rathnapura (Kalu Ganga) | 2.31 | 🟢 Normal | 0.160 | 🔺 Rising |
| 2026-12-09 18:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.29 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-09 18:02:33 | Wellawaya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-09 18:02:01 | Ellagawa (Kalu Ganga) | 5.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-09 18:01:31 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:03:07 | Giriulla (Maha Oya) | 3.70 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:01:44 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:04:14 | Norwood (Kelani Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:03:00 | Katharagama (Menik Ganga) | 2.04 | 🟢 Normal | 0.000 |  |
| 2026-12-09 18:08:48 | Baddegama (Gin Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-09 18:04:38 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-12-09 18:02:17 | Badalgama (Maha Oya) | 4.44 | 🟢 Normal | -0.010 |  |
| 2026-12-09 18:03:31 | Peradeniya (Mahaweli Ganga) | 3.92 | 🟢 Normal | -0.011 |  |
| 2026-12-09 17:08:38 | Moraketiya (Walawe Ganga) | 2.68 | 🟢 Normal | -0.018 |  |
| 2026-12-09 18:05:16 | Thanamalwila (Kirindi Oya) | 1.72 | 🟢 Normal | -0.019 |  |
| 2026-12-09 18:01:20 | Nawalapitiya (Mahaweli Ganga) | 1.55 | 🟢 Normal | -0.020 |  |
| 2026-12-09 18:01:14 | Pitabeddara (Nilwala Ganga) | 1.37 | 🟢 Normal | -0.020 |  |
| 2026-12-09 18:02:46 | Panadugama (Nilwala Ganga) | 4.38 | 🟢 Normal | -0.021 |  |
| 2026-12-09 18:13:44 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.021 |  |
| 2026-12-09 18:06:57 | Dunamale (Aththanagalu Oya) | 2.44 | 🟢 Normal | -0.022 |  |
| 2026-12-09 18:01:51 | Glencourse (Kelani Ganga) | 10.73 | 🟢 Normal | -0.033 |  |
| 2026-12-09 18:03:01 | Hanwella (Kelani Ganga) | 2.67 | 🟢 Normal | -0.040 |  |
| 2026-12-09 18:08:04 | Holombuwa (Kelani Ganga) | 1.51 | 🟢 Normal | -0.049 |  |
| 2026-12-09 18:03:02 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | -0.049 |  |
| 2026-12-09 18:06:42 | Kithulgala (Kelani Ganga) | 1.86 | 🟢 Normal | -0.056 |  |
| 2026-12-09 18:00:26 | Siyambalanduwa (Heda Oya) | 2.85 | 🟢 Normal | -0.063 |  |
| 2026-12-09 18:00:56 | Putupaula (Kalu Ganga) | 0.59 | 🟢 Normal | -0.122 |  |
| 2026-12-09 18:00:28 | Thaldena (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.177 |  |
| 2026-12-09 18:01:59 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.197 |  |
| 2026-12-09 18:01:29 | Nakkala (Kumbukkan Oya) | 3.30 | 🟢 Normal | -0.226 |  |
| 2026-12-09 18:01:31 | Weraganthota (Mahaweli Ganga) | 3.95 | 🟢 Normal | -0.278 |  |
| 2026-12-09 17:00:58 | Padiyathalawa (Maduru Oya) | 3.30 | 🟢 Normal | -0.933 |  |
| 2026-12-09 18:07:01 | Thawalama (Gin Ganga) | 1.89 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)