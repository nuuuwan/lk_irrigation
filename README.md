# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_23:25:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,533 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Thalgahagoda — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 23:25:23 | Thalgahagoda (Nilwala Ganga) | 1.54 | 🟡 Alert | 0.015 | 🔺 Rising |
| 2026-12-06 23:14:35 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-06 23:09:48 | Katharagama (Menik Ganga) | 0.04 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 23:09:37 | Baddegama (Gin Ganga) | 2.50 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-06 23:07:23 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-06 23:06:39 | Glencourse (Kelani Ganga) | 10.98 | 🟢 Normal | 0.186 | 🔺 Rising |
| 2026-12-06 23:06:07 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-06 23:05:58 | Rathnapura (Kalu Ganga) | 2.47 | 🟢 Normal | -0.029 |  |
| 2026-12-06 23:05:44 | Padiyathalawa (Maduru Oya) | 2.70 | 🟢 Normal | -0.104 |  |
| 2026-12-06 23:05:37 | Peradeniya (Mahaweli Ganga) | 3.82 | 🟢 Normal | -0.104 |  |
| 2026-12-06 23:05:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.24 | 🟢 Normal | -0.051 |  |
| 2026-12-06 23:04:53 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 23:04:52 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.428 | 🔺 Rising |
| 2026-12-06 23:04:48 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-06 23:04:34 | Horowpothana (Yan Oya) | 6.03 | 🟡 Alert | 0.066 | 🔺 Rising |
| 2026-12-06 23:04:28 | Ellagawa (Kalu Ganga) | 5.78 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-06 23:04:16 | Nakkala (Kumbukkan Oya) | 2.02 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-06 23:04:13 | Holombuwa (Kelani Ganga) | 1.21 | 🟢 Normal | -0.072 |  |
| 2026-12-06 23:03:44 | Hanwella (Kelani Ganga) | 1.82 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-06 23:03:07 | Magura (Kalu Ganga) | 2.22 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-06 23:03:01 | Pitabeddara (Nilwala Ganga) | 3.75 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-06 23:03:00 | Thaldena (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-06 23:02:58 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 23:02:38 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 23:02:36 | Moragaswewa (Deduru Oya) | 4.23 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 23:02:30 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-06 23:02:28 | Thawalama (Gin Ganga) | 2.94 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-06 23:02:26 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.081 |  |
| 2026-12-06 23:02:21 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-06 23:02:07 | Siyambalanduwa (Heda Oya) | 2.92 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-06 23:02:03 | Manampitiya (Mahaweli Ganga) | 4.35 | 🟠 Minor Flood | 0.066 | 🔺 Rising |
| 2026-12-06 23:01:34 | Giriulla (Maha Oya) | 3.28 | 🟢 Normal | 0.736 | 🔺 Rising |
| 2026-12-06 23:01:31 | Panadugama (Nilwala Ganga) | 6.01 | 🟠 Minor Flood | 0.063 | 🔺 Rising |
| 2026-12-06 23:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 23:00:30 | Nawalapitiya (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.050 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 23:02:03 | Manampitiya (Mahaweli Ganga) | 4.35 | 🟠 Minor Flood | 0.066 | 🔺 Rising |
| 2026-12-06 23:01:31 | Panadugama (Nilwala Ganga) | 6.01 | 🟠 Minor Flood | 0.063 | 🔺 Rising |
| 2026-12-06 23:04:34 | Horowpothana (Yan Oya) | 6.03 | 🟡 Alert | 0.066 | 🔺 Rising |
| 2026-12-06 23:25:23 | Thalgahagoda (Nilwala Ganga) | 1.54 | 🟡 Alert | 0.015 | 🔺 Rising |
| 2026-12-06 22:05:08 | Urawa (Nilwala Ganga) | 2.52 | 🟡 Alert | -0.231 |  |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-06 23:01:34 | Giriulla (Maha Oya) | 3.28 | 🟢 Normal | 0.736 | 🔺 Rising |
| 2026-12-06 23:04:52 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.428 | 🔺 Rising |
| 2026-12-06 23:04:16 | Nakkala (Kumbukkan Oya) | 2.02 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-06 23:06:39 | Glencourse (Kelani Ganga) | 10.98 | 🟢 Normal | 0.186 | 🔺 Rising |
| 2026-12-06 23:02:28 | Thawalama (Gin Ganga) | 2.94 | 🟢 Normal | 0.167 | 🔺 Rising |
| 2026-12-06 23:03:44 | Hanwella (Kelani Ganga) | 1.82 | 🟢 Normal | 0.155 | 🔺 Rising |
| 2026-12-06 23:02:07 | Siyambalanduwa (Heda Oya) | 2.92 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-06 23:04:28 | Ellagawa (Kalu Ganga) | 5.78 | 🟢 Normal | 0.130 | 🔺 Rising |
| 2026-12-06 23:04:48 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-06 23:02:58 | Moraketiya (Walawe Ganga) | 2.40 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 23:03:01 | Pitabeddara (Nilwala Ganga) | 3.75 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-06 23:03:07 | Magura (Kalu Ganga) | 2.22 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-06 23:09:37 | Baddegama (Gin Ganga) | 2.50 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-06 23:02:30 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-06 23:02:21 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-06 23:02:36 | Moragaswewa (Deduru Oya) | 4.23 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 23:06:07 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-06 23:04:53 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 23:02:38 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 23:09:48 | Katharagama (Menik Ganga) | 0.04 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 23:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 23:07:23 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 23:14:35 | Norwood (Kelani Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-06 23:03:00 | Thaldena (Mahaweli Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-06 23:05:58 | Rathnapura (Kalu Ganga) | 2.47 | 🟢 Normal | -0.029 |  |
| 2026-12-06 23:00:30 | Nawalapitiya (Mahaweli Ganga) | 1.53 | 🟢 Normal | -0.050 |  |
| 2026-12-06 23:05:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.24 | 🟢 Normal | -0.051 |  |
| 2026-12-06 23:04:13 | Holombuwa (Kelani Ganga) | 1.21 | 🟢 Normal | -0.072 |  |
| 2026-12-06 23:02:26 | Deraniyagala (Kelani Ganga) | 1.06 | 🟢 Normal | -0.081 |  |
| 2026-12-06 23:05:37 | Peradeniya (Mahaweli Ganga) | 3.82 | 🟢 Normal | -0.104 |  |
| 2026-12-06 23:05:44 | Padiyathalawa (Maduru Oya) | 2.70 | 🟢 Normal | -0.104 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)