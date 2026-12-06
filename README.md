# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_00:17:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,572 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 00:17:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.22 | 🟢 Normal | -0.017 |  |
| 2026-12-07 00:14:16 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:12:51 | Urawa (Nilwala Ganga) | 2.10 | 🟢 Normal | -15.652 |  |
| 2026-12-07 00:12:43 | Nagalagam Street (Kelani Ganga) | 0.79 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-07 00:12:28 | Urawa (Nilwala Ganga) | 2.20 | 🟢 Normal | -15.652 |  |
| 2026-12-07 00:11:50 | Ellagawa (Kalu Ganga) | 5.87 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 00:10:55 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-07 00:10:30 | Thalgahagoda (Nilwala Ganga) | 1.56 | 🟡 Alert | 0.027 | 🔺 Rising |
| 2026-12-07 00:10:15 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | -0.093 |  |
| 2026-12-07 00:09:45 | Pitabeddara (Nilwala Ganga) | 3.75 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:09:42 | Hanwella (Kelani Ganga) | 2.04 | 🟢 Normal | 0.200 | 🔺 Rising |
| 2026-12-07 00:08:11 | Katharagama (Menik Ganga) | 0.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 00:07:45 | Peradeniya (Mahaweli Ganga) | 3.74 | 🟢 Normal | -0.077 |  |
| 2026-12-07 00:07:18 | Thanamalwila (Kirindi Oya) | 1.15 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-07 00:06:49 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-07 00:05:52 | Holombuwa (Kelani Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:05:29 | Holombuwa (Kelani Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:05:19 | Thawalama (Gin Ganga) | 3.05 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-07 00:05:15 | Baddegama (Gin Ganga) | 2.54 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-07 00:04:44 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:04:39 | Deraniyagala (Kelani Ganga) | 0.97 | 🟢 Normal | -0.087 |  |
| 2026-12-07 00:04:28 | Rathnapura (Kalu Ganga) | 2.42 | 🟢 Normal | -0.051 |  |
| 2026-12-07 00:04:14 | Horowpothana (Yan Oya) | 6.06 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-07 00:04:12 | Panadugama (Nilwala Ganga) | 6.07 | 🟠 Minor Flood | 0.057 | 🔺 Rising |
| 2026-12-07 00:04:02 | Giriulla (Maha Oya) | 3.55 | 🟢 Normal | 0.259 | 🔺 Rising |
| 2026-12-07 00:03:23 | Moraketiya (Walawe Ganga) | 2.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 00:03:13 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-07 00:03:08 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:03:04 | Thaldena (Mahaweli Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-07 00:03:02 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:02:37 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:02:21 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.021 |  |
| 2026-12-07 00:02:20 | Nakkala (Kumbukkan Oya) | 2.16 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-07 00:02:13 | Siyambalanduwa (Heda Oya) | 3.00 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 00:02:00 | Manampitiya (Mahaweli Ganga) | 4.41 | 🟠 Minor Flood | 0.060 | 🔺 Rising |
| 2026-12-07 00:01:50 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-07 00:01:34 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:01:28 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.049 |  |
| 2026-12-07 00:01:00 | Moragaswewa (Deduru Oya) | 4.26 | 🟢 Normal | 0.031 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 00:02:00 | Manampitiya (Mahaweli Ganga) | 4.41 | 🟠 Minor Flood | 0.060 | 🔺 Rising |
| 2026-12-07 00:04:12 | Panadugama (Nilwala Ganga) | 6.07 | 🟠 Minor Flood | 0.057 | 🔺 Rising |
| 2026-12-07 00:04:14 | Horowpothana (Yan Oya) | 6.06 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-07 00:10:30 | Thalgahagoda (Nilwala Ganga) | 1.56 | 🟡 Alert | 0.027 | 🔺 Rising |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-07 00:04:02 | Giriulla (Maha Oya) | 3.55 | 🟢 Normal | 0.259 | 🔺 Rising |
| 2026-12-07 00:09:42 | Hanwella (Kelani Ganga) | 2.04 | 🟢 Normal | 0.200 | 🔺 Rising |
| 2026-12-07 00:02:20 | Nakkala (Kumbukkan Oya) | 2.16 | 🟢 Normal | 0.145 | 🔺 Rising |
| 2026-12-07 00:05:19 | Thawalama (Gin Ganga) | 3.05 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-07 00:11:50 | Ellagawa (Kalu Ganga) | 5.87 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 00:02:13 | Siyambalanduwa (Heda Oya) | 3.00 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 00:01:50 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-07 00:03:23 | Moraketiya (Walawe Ganga) | 2.45 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 00:05:15 | Baddegama (Gin Ganga) | 2.54 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-07 00:06:49 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-07 00:10:55 | Putupaula (Kalu Ganga) | 0.79 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-07 00:01:00 | Moragaswewa (Deduru Oya) | 4.26 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-07 00:07:18 | Thanamalwila (Kirindi Oya) | 1.15 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-07 00:12:43 | Nagalagam Street (Kelani Ganga) | 0.79 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-07 00:03:13 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-07 00:08:11 | Katharagama (Menik Ganga) | 0.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 00:03:08 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:01:34 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:09:45 | Pitabeddara (Nilwala Ganga) | 3.75 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:14:16 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:03:02 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:04:44 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:05:52 | Holombuwa (Kelani Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-07 00:03:04 | Thaldena (Mahaweli Ganga) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-12-07 00:17:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.22 | 🟢 Normal | -0.017 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-07 00:02:21 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.021 |  |
| 2026-12-07 00:01:28 | Nawalapitiya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.049 |  |
| 2026-12-07 00:04:28 | Rathnapura (Kalu Ganga) | 2.42 | 🟢 Normal | -0.051 |  |
| 2026-12-07 00:07:45 | Peradeniya (Mahaweli Ganga) | 3.74 | 🟢 Normal | -0.077 |  |
| 2026-12-07 00:04:39 | Deraniyagala (Kelani Ganga) | 0.97 | 🟢 Normal | -0.087 |  |
| 2026-12-07 00:10:15 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | -0.093 |  |
| 2026-12-07 00:12:51 | Urawa (Nilwala Ganga) | 2.10 | 🟢 Normal | -15.652 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)