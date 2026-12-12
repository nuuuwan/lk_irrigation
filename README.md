# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_16:24:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,637 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 16:24:14 | Thanthirimale (Malwathu Oya) | 6.14 | 🟡 Alert | -0.045 |  |
| 2026-12-12 16:15:48 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-12 16:15:29 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:13:17 | Moragaswewa (Deduru Oya) | 1.43 | 🟢 Normal | -0.017 |  |
| 2026-12-12 16:11:33 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-12 16:10:01 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-12 16:09:38 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:09:38 | Peradeniya (Mahaweli Ganga) | 3.38 | 🟢 Normal | -0.018 |  |
| 2026-12-12 16:09:10 | Thalgahagoda (Nilwala Ganga) | 0.67 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-12 16:09:00 | Baddegama (Gin Ganga) | 1.18 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 16:08:06 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:08:05 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-12 16:07:32 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:06:40 | Ellagawa (Kalu Ganga) | 4.83 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:06:16 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-12 16:06:05 | Manampitiya (Mahaweli Ganga) | 3.16 | 🟡 Alert | -0.028 |  |
| 2026-12-12 16:06:04 | Thanamalwila (Kirindi Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:05:54 | Weraganthota (Mahaweli Ganga) | -0.04 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-12 16:05:46 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | -0.009 |  |
| 2026-12-12 16:05:42 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:04:46 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-12 16:04:41 | Badalgama (Maha Oya) | 2.97 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:04:31 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-12 16:03:51 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:50 | Glencourse (Kelani Ganga) | 9.77 | 🟢 Normal | -0.039 |  |
| 2026-12-12 16:03:41 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:27 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:20 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-12 16:03:17 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:09 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:02:48 | Hanwella (Kelani Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:02:40 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:02:40 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-12 16:02:37 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:02:20 | Thaldena (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.040 |  |
| 2026-12-12 16:02:17 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:01:53 | Siyambalanduwa (Heda Oya) | 1.85 | 🟢 Normal | -0.070 |  |
| 2026-12-12 16:01:49 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.040 |  |
| 2026-12-12 16:00:18 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | -0.022 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 16:06:05 | Manampitiya (Mahaweli Ganga) | 3.16 | 🟡 Alert | -0.028 |  |
| 2026-12-12 16:24:14 | Thanthirimale (Malwathu Oya) | 6.14 | 🟡 Alert | -0.045 |  |
| 2026-12-12 16:10:01 | Rathnapura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-12 16:04:46 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-12 16:03:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-12 16:05:54 | Weraganthota (Mahaweli Ganga) | -0.04 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-12 16:06:16 | Putupaula (Kalu Ganga) | 0.76 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-12 16:02:40 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-12 16:11:33 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-12 16:09:10 | Thalgahagoda (Nilwala Ganga) | 0.67 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-12 16:15:48 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-12 16:08:05 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-12 16:09:00 | Baddegama (Gin Ganga) | 1.18 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-12 16:07:32 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:02:17 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:27 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:02:37 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:17 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:02:48 | Hanwella (Kelani Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:06:40 | Ellagawa (Kalu Ganga) | 4.83 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:02:40 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:20 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:15:29 | Katharagama (Menik Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:04:41 | Badalgama (Maha Oya) | 2.97 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:03:51 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 16:05:46 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | -0.009 |  |
| 2026-12-12 16:06:04 | Thanamalwila (Kirindi Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:03:09 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:09:38 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:08:06 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:02:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-12 16:13:17 | Moragaswewa (Deduru Oya) | 1.43 | 🟢 Normal | -0.017 |  |
| 2026-12-12 16:09:38 | Peradeniya (Mahaweli Ganga) | 3.38 | 🟢 Normal | -0.018 |  |
| 2026-12-12 16:00:18 | Horowpothana (Yan Oya) | 2.50 | 🟢 Normal | -0.022 |  |
| 2026-12-12 16:03:50 | Glencourse (Kelani Ganga) | 9.77 | 🟢 Normal | -0.039 |  |
| 2026-12-12 16:02:20 | Thaldena (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.040 |  |
| 2026-12-12 16:01:49 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.040 |  |
| 2026-12-12 16:04:31 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-12 16:01:53 | Siyambalanduwa (Heda Oya) | 1.85 | 🟢 Normal | -0.070 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)