# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_12:12:29-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,185 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 12:12:29 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:11:10 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-15 12:07:15 | Badalgama (Maha Oya) | 4.17 | 🟢 Normal | -0.142 |  |
| 2026-12-15 12:06:44 | Holombuwa (Kelani Ganga) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-15 12:06:34 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:06:11 | Glencourse (Kelani Ganga) | 11.43 | 🟢 Normal | -0.203 |  |
| 2026-12-15 12:05:16 | Moragaswewa (Deduru Oya) | 3.91 | 🟢 Normal | -0.029 |  |
| 2026-12-15 12:05:12 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | -0.304 |  |
| 2026-12-15 12:05:01 | Urawa (Nilwala Ganga) | 1.36 | 🟢 Normal | -0.043 |  |
| 2026-12-15 12:04:48 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:04:44 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:04:39 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:04:21 | Katharagama (Menik Ganga) | 0.05 | 🟢 Normal | -0.020 |  |
| 2026-12-15 12:03:35 | Manampitiya (Mahaweli Ganga) | 3.32 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 12:03:24 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.022 |  |
| 2026-12-15 12:03:22 | Galgamuwa (Mee Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:03:18 | Hanwella (Kelani Ganga) | 3.87 | 🟢 Normal | -0.090 |  |
| 2026-12-15 12:03:14 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | -0.041 |  |
| 2026-12-15 12:03:05 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:02:57 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:02:55 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:02:40 | Giriulla (Maha Oya) | 2.73 | 🟢 Normal | -0.161 |  |
| 2026-12-15 12:02:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:02:37 | Rathnapura (Kalu Ganga) | 3.68 | 🟢 Normal | -0.214 |  |
| 2026-12-15 12:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:02:31 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | -0.063 |  |
| 2026-12-15 12:02:23 | Thanthirimale (Malwathu Oya) | 2.42 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:02:22 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:02:20 | Thanamalwila (Kirindi Oya) | 1.66 | 🟢 Normal | -0.040 |  |
| 2026-12-15 12:01:48 | Panadugama (Nilwala Ganga) | 5.32 | 🟡 Alert | -0.097 |  |
| 2026-12-15 12:01:36 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:01:30 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | -0.022 |  |
| 2026-12-15 12:01:27 | Weraganthota (Mahaweli Ganga) | -0.04 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-15 12:01:24 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.040 |  |
| 2026-12-15 12:01:13 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-15 12:01:01 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:00:56 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:00:55 | Ellagawa (Kalu Ganga) | 7.00 | 🟢 Normal | 0.040 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 12:03:35 | Manampitiya (Mahaweli Ganga) | 3.32 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-15 11:09:47 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | 0.000 |  |
| 2026-12-15 12:01:48 | Panadugama (Nilwala Ganga) | 5.32 | 🟡 Alert | -0.097 |  |
| 2026-12-15 12:01:27 | Weraganthota (Mahaweli Ganga) | -0.04 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-15 12:00:55 | Ellagawa (Kalu Ganga) | 7.00 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-15 12:01:13 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-15 12:02:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:12:29 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:03:22 | Galgamuwa (Mee Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:04:48 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:02:55 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:02:22 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:04:39 | Putupaula (Kalu Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:06:34 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:02:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:11:10 | Magura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-15 12:01:36 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:00:56 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:02:57 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:04:44 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:03:05 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:02:23 | Thanthirimale (Malwathu Oya) | 2.42 | 🟢 Normal | -0.010 |  |
| 2026-12-15 12:06:44 | Holombuwa (Kelani Ganga) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-15 12:04:21 | Katharagama (Menik Ganga) | 0.05 | 🟢 Normal | -0.020 |  |
| 2026-12-15 12:01:30 | Peradeniya (Mahaweli Ganga) | 3.36 | 🟢 Normal | -0.022 |  |
| 2026-12-15 12:03:24 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.022 |  |
| 2026-12-15 12:05:16 | Moragaswewa (Deduru Oya) | 3.91 | 🟢 Normal | -0.029 |  |
| 2026-12-15 12:02:20 | Thanamalwila (Kirindi Oya) | 1.66 | 🟢 Normal | -0.040 |  |
| 2026-12-15 12:01:24 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.040 |  |
| 2026-12-15 12:03:14 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | -0.041 |  |
| 2026-12-15 12:05:01 | Urawa (Nilwala Ganga) | 1.36 | 🟢 Normal | -0.043 |  |
| 2026-12-15 12:02:31 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | -0.063 |  |
| 2026-12-15 12:03:18 | Hanwella (Kelani Ganga) | 3.87 | 🟢 Normal | -0.090 |  |
| 2026-12-15 12:07:15 | Badalgama (Maha Oya) | 4.17 | 🟢 Normal | -0.142 |  |
| 2026-12-15 12:02:40 | Giriulla (Maha Oya) | 2.73 | 🟢 Normal | -0.161 |  |
| 2026-12-15 12:06:11 | Glencourse (Kelani Ganga) | 11.43 | 🟢 Normal | -0.203 |  |
| 2026-12-15 12:02:37 | Rathnapura (Kalu Ganga) | 3.68 | 🟢 Normal | -0.214 |  |
| 2026-12-15 11:08:17 | Pitabeddara (Nilwala Ganga) | 2.17 | 🟢 Normal | -0.231 |  |
| 2026-12-15 12:05:12 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | -0.304 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)