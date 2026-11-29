# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_07:04:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **328,639 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Panadugama — Alert; 🟡 Dunamale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **23** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 07:04:08 | Hanwella (Kelani Ganga) | 3.06 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-29 07:03:59 | Rathnapura (Kalu Ganga) | 4.18 | 🟢 Normal | -0.170 |  |
| 2026-11-29 07:03:45 | Moragaswewa (Deduru Oya) | 1.26 | 🟢 Normal | -0.039 |  |
| 2026-11-29 07:03:44 | Ellagawa (Kalu Ganga) | 6.78 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-11-29 07:03:42 | Panadugama (Nilwala Ganga) | 5.44 | 🟡 Alert | -0.010 |  |
| 2026-11-29 07:03:34 | Giriulla (Maha Oya) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-11-29 07:03:03 | Pitabeddara (Nilwala Ganga) | 1.90 | 🟢 Normal | -0.040 |  |
| 2026-11-29 07:03:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.94 | 🟢 Normal | -0.058 |  |
| 2026-11-29 07:02:58 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | -0.094 |  |
| 2026-11-29 07:02:38 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 07:02:36 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-11-29 07:02:34 | Nakkala (Kumbukkan Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-11-29 07:02:29 | Manampitiya (Mahaweli Ganga) | 1.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 07:02:22 | Dunamale (Aththanagalu Oya) | 3.50 | 🟡 Alert | -0.063 |  |
| 2026-11-29 07:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-11-29 07:02:07 | Kuda Oya (Kirindi Oya) | 2.01 | 🟢 Normal | -0.023 |  |
| 2026-11-29 07:01:39 | Thaldena (Mahaweli Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-11-29 07:01:39 | Padiyathalawa (Maduru Oya) | 0.56 | 🟢 Normal | -0.011 |  |
| 2026-11-29 07:01:33 | Thanamalwila (Kirindi Oya) | 1.77 | 🟢 Normal | -0.030 |  |
| 2026-11-29 07:01:19 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.345 | 🔺 Rising |
| 2026-11-29 07:00:52 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | 0.056 | 🔺 Rising |
| 2026-11-29 07:00:20 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.021 |  |
| 2026-11-29 06:36:51 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.001 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 07:00:52 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | 0.056 | 🔺 Rising |
| 2026-11-29 07:03:42 | Panadugama (Nilwala Ganga) | 5.44 | 🟡 Alert | -0.010 |  |
| 2026-11-29 07:02:22 | Dunamale (Aththanagalu Oya) | 3.50 | 🟡 Alert | -0.063 |  |
| 2026-11-29 07:01:19 | Kithulgala (Kelani Ganga) | 1.92 | 🟢 Normal | 0.345 | 🔺 Rising |
| 2026-11-29 06:01:35 | Putupaula (Kalu Ganga) | 1.50 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-11-29 07:03:44 | Ellagawa (Kalu Ganga) | 6.78 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-11-29 07:04:08 | Hanwella (Kelani Ganga) | 3.06 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-11-29 07:02:38 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-29 07:02:29 | Manampitiya (Mahaweli Ganga) | 1.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-29 06:06:05 | Baddegama (Gin Ganga) | 2.64 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-11-29 06:36:51 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.001 |  |
| 2026-11-28 23:07:22 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 07:02:36 | Siyambalanduwa (Heda Oya) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:02:16 | Katharagama (Menik Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:08:08 | Holombuwa (Kelani Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-11-29 06:08:19 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | -0.004 |  |
| 2026-11-29 06:07:04 | Peradeniya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.009 |  |
| 2026-11-29 07:03:34 | Giriulla (Maha Oya) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-11-29 07:02:34 | Nakkala (Kumbukkan Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-11-29 06:02:07 | Badalgama (Maha Oya) | 3.21 | 🟢 Normal | -0.010 |  |
| 2026-11-29 07:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-11-29 07:01:39 | Thaldena (Mahaweli Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-11-29 07:01:39 | Padiyathalawa (Maduru Oya) | 0.56 | 🟢 Normal | -0.011 |  |
| 2026-11-29 06:07:31 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | -0.019 |  |
| 2026-11-29 06:05:42 | Horowpothana (Yan Oya) | 2.24 | 🟢 Normal | -0.019 |  |
| 2026-11-29 07:00:20 | Wellawaya (Kirindi Oya) | 1.45 | 🟢 Normal | -0.021 |  |
| 2026-11-29 07:02:07 | Kuda Oya (Kirindi Oya) | 2.01 | 🟢 Normal | -0.023 |  |
| 2026-11-29 06:12:20 | Weraganthota (Mahaweli Ganga) | -1.83 | 🟢 Normal | -0.026 |  |
| 2026-11-29 07:01:33 | Thanamalwila (Kirindi Oya) | 1.77 | 🟢 Normal | -0.030 |  |
| 2026-11-29 07:03:45 | Moragaswewa (Deduru Oya) | 1.26 | 🟢 Normal | -0.039 |  |
| 2026-11-29 07:03:03 | Pitabeddara (Nilwala Ganga) | 1.90 | 🟢 Normal | -0.040 |  |
| 2026-11-29 06:04:51 | Deraniyagala (Kelani Ganga) | 1.03 | 🟢 Normal | -0.046 |  |
| 2026-11-29 07:03:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.94 | 🟢 Normal | -0.058 |  |
| 2026-11-29 06:09:23 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.082 |  |
| 2026-11-29 06:03:27 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | -0.090 |  |
| 2026-11-29 07:02:58 | Glencourse (Kelani Ganga) | 11.05 | 🟢 Normal | -0.094 |  |
| 2026-11-29 06:01:56 | Thawalama (Gin Ganga) | 2.49 | 🟢 Normal | -0.112 |  |
| 2026-11-29 06:01:28 | Magura (Kalu Ganga) | 3.47 | 🟢 Normal | -0.139 |  |
| 2026-11-29 07:03:59 | Rathnapura (Kalu Ganga) | 4.18 | 🟢 Normal | -0.170 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)