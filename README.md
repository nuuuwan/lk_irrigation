# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_10:10:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,945 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 10:10:53 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.009 |  |
| 2026-12-07 10:10:23 | Holombuwa (Kelani Ganga) | 1.30 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-07 10:10:22 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.028 |  |
| 2026-12-07 10:09:41 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.000 |  |
| 2026-12-07 10:09:29 | Pitabeddara (Nilwala Ganga) | 1.89 | 🟢 Normal | -0.053 |  |
| 2026-12-07 10:08:28 | Thalgahagoda (Nilwala Ganga) | 1.68 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-07 10:08:01 | Deraniyagala (Kelani Ganga) | 0.97 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 10:07:06 | Peradeniya (Mahaweli Ganga) | 4.65 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-07 10:06:46 | Badalgama (Maha Oya) | 3.59 | 🟢 Normal | -0.078 |  |
| 2026-12-07 10:06:40 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.030 |  |
| 2026-12-07 10:06:30 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | -0.056 |  |
| 2026-12-07 10:06:07 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 10:04:46 | Moragaswewa (Deduru Oya) | 3.72 | 🟢 Normal | -0.038 |  |
| 2026-12-07 10:04:44 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:04:42 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:04:14 | Galgamuwa (Mee Oya) | 1.33 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 10:03:38 | Manampitiya (Mahaweli Ganga) | 4.61 | 🟠 Minor Flood | 0.194 | 🔺 Rising |
| 2026-12-07 10:03:28 | Glencourse (Kelani Ganga) | 10.34 | 🟢 Normal | -0.064 |  |
| 2026-12-07 10:03:26 | Thaldena (Mahaweli Ganga) | 1.46 | 🟢 Normal | -0.064 |  |
| 2026-12-07 10:03:21 | Hanwella (Kelani Ganga) | 2.31 | 🟢 Normal | -0.050 |  |
| 2026-12-07 10:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.048 |  |
| 2026-12-07 10:03:11 | Moraketiya (Walawe Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:02:49 | Nakkala (Kumbukkan Oya) | 2.25 | 🟢 Normal | -0.049 |  |
| 2026-12-07 10:02:36 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:02:34 | Weraganthota (Mahaweli Ganga) | 2.16 | 🟢 Normal | 0.113 | 🔺 Rising |
| 2026-12-07 10:02:29 | Ellagawa (Kalu Ganga) | 5.98 | 🟢 Normal | -0.030 |  |
| 2026-12-07 10:02:27 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | -0.194 |  |
| 2026-12-07 10:02:25 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 10:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.39 | 🟢 Normal | -0.010 |  |
| 2026-12-07 10:02:08 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:02:02 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | -0.022 |  |
| 2026-12-07 10:01:59 | Giriulla (Maha Oya) | 2.38 | 🟢 Normal | -0.070 |  |
| 2026-12-07 10:01:55 | Panadugama (Nilwala Ganga) | 6.00 | 🟠 Minor Flood | -0.048 |  |
| 2026-12-07 10:01:16 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-07 10:01:09 | Thanthirimale (Malwathu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:00:34 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-07 10:00:08 | Siyambalanduwa (Heda Oya) | 3.64 | 🟢 Normal | -0.073 |  |
| 2026-12-07 09:59:48 | Padiyathalawa (Maduru Oya) | 2.20 | 🟢 Normal | -0.351 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 10:03:38 | Manampitiya (Mahaweli Ganga) | 4.61 | 🟠 Minor Flood | 0.194 | 🔺 Rising |
| 2026-12-07 10:01:55 | Panadugama (Nilwala Ganga) | 6.00 | 🟠 Minor Flood | -0.048 |  |
| 2026-12-07 10:08:28 | Thalgahagoda (Nilwala Ganga) | 1.68 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-12-07 10:09:41 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.000 |  |
| 2026-12-07 10:10:23 | Holombuwa (Kelani Ganga) | 1.30 | 🟢 Normal | 0.209 | 🔺 Rising |
| 2026-12-07 10:02:34 | Weraganthota (Mahaweli Ganga) | 2.16 | 🟢 Normal | 0.113 | 🔺 Rising |
| 2026-12-07 10:07:06 | Peradeniya (Mahaweli Ganga) | 4.65 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-07 10:08:01 | Deraniyagala (Kelani Ganga) | 0.97 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 10:00:34 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-07 10:04:14 | Galgamuwa (Mee Oya) | 1.33 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-07 10:02:25 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 10:06:07 | Katharagama (Menik Ganga) | 0.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 10:02:36 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:04:44 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:03:11 | Moraketiya (Walawe Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:04:42 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:01:09 | Thanthirimale (Malwathu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:02:08 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 10:10:53 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.009 |  |
| 2026-12-07 09:03:49 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-07 10:01:16 | Yaka Wewa (Ma Oya) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-07 10:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.39 | 🟢 Normal | -0.010 |  |
| 2026-12-07 10:02:02 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | -0.022 |  |
| 2026-12-07 10:10:22 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.028 |  |
| 2026-12-07 10:06:40 | Rathnapura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.030 |  |
| 2026-12-07 10:02:29 | Ellagawa (Kalu Ganga) | 5.98 | 🟢 Normal | -0.030 |  |
| 2026-12-07 10:04:46 | Moragaswewa (Deduru Oya) | 3.72 | 🟢 Normal | -0.038 |  |
| 2026-12-07 10:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.048 |  |
| 2026-12-07 10:02:49 | Nakkala (Kumbukkan Oya) | 2.25 | 🟢 Normal | -0.049 |  |
| 2026-12-07 10:03:21 | Hanwella (Kelani Ganga) | 2.31 | 🟢 Normal | -0.050 |  |
| 2026-12-07 10:09:29 | Pitabeddara (Nilwala Ganga) | 1.89 | 🟢 Normal | -0.053 |  |
| 2026-12-07 10:06:30 | Thawalama (Gin Ganga) | 2.19 | 🟢 Normal | -0.056 |  |
| 2026-12-07 10:03:28 | Glencourse (Kelani Ganga) | 10.34 | 🟢 Normal | -0.064 |  |
| 2026-12-07 10:03:26 | Thaldena (Mahaweli Ganga) | 1.46 | 🟢 Normal | -0.064 |  |
| 2026-12-07 10:01:59 | Giriulla (Maha Oya) | 2.38 | 🟢 Normal | -0.070 |  |
| 2026-12-07 10:00:08 | Siyambalanduwa (Heda Oya) | 3.64 | 🟢 Normal | -0.073 |  |
| 2026-12-07 10:06:46 | Badalgama (Maha Oya) | 3.59 | 🟢 Normal | -0.078 |  |
| 2026-12-07 10:02:27 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | -0.194 |  |
| 2026-12-07 09:59:48 | Padiyathalawa (Maduru Oya) | 2.20 | 🟢 Normal | -0.351 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)