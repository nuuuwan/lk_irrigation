# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_08:17:04-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,693 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Panadugama — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 08:17:04 | Padiyathalawa (Maduru Oya) | 0.55 | 🟢 Normal | -0.008 |  |
| 2026-11-29 08:16:49 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:10:48 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:09:51 | Magura (Kalu Ganga) | 3.28 | 🟢 Normal | -0.076 |  |
| 2026-11-29 08:08:22 | Rathnapura (Kalu Ganga) | 3.99 | 🟢 Normal | -0.177 |  |
| 2026-11-29 08:07:43 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | -0.019 |  |
| 2026-11-29 08:07:36 | Glencourse (Kelani Ganga) | 10.90 | 🟢 Normal | -0.139 |  |
| 2026-11-29 08:06:17 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-11-29 08:06:13 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | -0.021 |  |
| 2026-11-29 08:05:56 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:05:46 | Thawalama (Gin Ganga) | 2.27 | 🟢 Normal | -0.031 |  |
| 2026-11-29 08:05:45 | Dunamale (Aththanagalu Oya) | 3.46 | 🟡 Alert | -0.038 |  |
| 2026-11-29 08:05:43 | Deraniyagala (Kelani Ganga) | 0.85 | 🟢 Normal | -0.061 |  |
| 2026-11-29 08:05:36 | Thaldena (Mahaweli Ganga) | 0.57 | 🟢 Normal | -0.009 |  |
| 2026-11-29 08:05:11 | Putupaula (Kalu Ganga) | 1.51 | 🟢 Normal | -0.021 |  |
| 2026-11-29 08:05:06 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:03:37 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-11-29 08:03:14 | Kuda Oya (Kirindi Oya) | 1.99 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:03:14 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-11-29 08:02:56 | Giriulla (Maha Oya) | 1.91 | 🟢 Normal | -0.010 |  |
| 2026-11-29 08:02:47 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | -0.166 |  |
| 2026-11-29 08:02:47 | Hanwella (Kelani Ganga) | 3.05 | 🟢 Normal | -0.010 |  |
| 2026-11-29 08:02:42 | Weraganthota (Mahaweli Ganga) | -1.60 | 🟢 Normal | -0.086 |  |
| 2026-11-29 08:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:02:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.92 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:02:35 | Ellagawa (Kalu Ganga) | 6.84 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-11-29 08:02:34 | Moragaswewa (Deduru Oya) | 1.22 | 🟢 Normal | -0.041 |  |
| 2026-11-29 08:02:10 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:01:47 | Manampitiya (Mahaweli Ganga) | 1.67 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-11-29 08:01:44 | Thanamalwila (Kirindi Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:01:32 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.134 |  |
| 2026-11-29 08:01:11 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-11-29 08:01:03 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | -0.011 |  |
| 2026-11-29 08:00:57 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | -0.011 |  |
| 2026-11-29 08:00:51 | Pitabeddara (Nilwala Ganga) | 1.83 | 🟢 Normal | -0.073 |  |
| 2026-11-29 08:00:48 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:00:28 | Nakkala (Kumbukkan Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-11-29 07:59:51 | Nakkala (Kumbukkan Oya) | 0.95 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 08:01:11 | Moraketiya (Walawe Ganga) | 3.15 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-11-29 08:07:43 | Panadugama (Nilwala Ganga) | 5.42 | 🟡 Alert | -0.019 |  |
| 2026-11-29 08:05:45 | Dunamale (Aththanagalu Oya) | 3.46 | 🟡 Alert | -0.038 |  |
| 2026-11-29 08:02:35 | Ellagawa (Kalu Ganga) | 6.84 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-11-29 08:01:47 | Manampitiya (Mahaweli Ganga) | 1.67 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-11-29 08:06:17 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-11-29 08:03:14 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-11-29 07:02:38 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 08:00:28 | Nakkala (Kumbukkan Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:16:49 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:02:10 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:05:56 | Katharagama (Menik Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-11-29 08:17:04 | Padiyathalawa (Maduru Oya) | 0.55 | 🟢 Normal | -0.008 |  |
| 2026-11-29 08:05:36 | Thaldena (Mahaweli Ganga) | 0.57 | 🟢 Normal | -0.009 |  |
| 2026-11-29 08:02:56 | Giriulla (Maha Oya) | 1.91 | 🟢 Normal | -0.010 |  |
| 2026-11-29 08:02:47 | Hanwella (Kelani Ganga) | 3.05 | 🟢 Normal | -0.010 |  |
| 2026-11-29 08:03:37 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-11-29 08:01:03 | Norwood (Kelani Ganga) | 0.91 | 🟢 Normal | -0.011 |  |
| 2026-11-29 08:00:57 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | -0.011 |  |
| 2026-11-29 08:03:14 | Kuda Oya (Kirindi Oya) | 1.99 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:00:48 | Wellawaya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:01:44 | Thanamalwila (Kirindi Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:10:48 | Urawa (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:05:06 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:02:38 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.92 | 🟢 Normal | -0.020 |  |
| 2026-11-29 08:06:13 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | -0.021 |  |
| 2026-11-29 08:05:11 | Putupaula (Kalu Ganga) | 1.51 | 🟢 Normal | -0.021 |  |
| 2026-11-29 08:05:46 | Thawalama (Gin Ganga) | 2.27 | 🟢 Normal | -0.031 |  |
| 2026-11-29 08:02:34 | Moragaswewa (Deduru Oya) | 1.22 | 🟢 Normal | -0.041 |  |
| 2026-11-29 08:05:43 | Deraniyagala (Kelani Ganga) | 0.85 | 🟢 Normal | -0.061 |  |
| 2026-11-29 08:00:51 | Pitabeddara (Nilwala Ganga) | 1.83 | 🟢 Normal | -0.073 |  |
| 2026-11-29 08:09:51 | Magura (Kalu Ganga) | 3.28 | 🟢 Normal | -0.076 |  |
| 2026-11-29 08:02:42 | Weraganthota (Mahaweli Ganga) | -1.60 | 🟢 Normal | -0.086 |  |
| 2026-11-29 08:01:32 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.134 |  |
| 2026-11-29 08:07:36 | Glencourse (Kelani Ganga) | 10.90 | 🟢 Normal | -0.139 |  |
| 2026-11-29 08:02:47 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | -0.166 |  |
| 2026-11-29 08:08:22 | Rathnapura (Kalu Ganga) | 3.99 | 🟢 Normal | -0.177 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)