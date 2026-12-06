# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_13:32:36-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,154 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 13:32:36 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 13:29:48 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-06 13:18:31 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | -0.049 |  |
| 2026-12-06 13:15:33 | Rathnapura (Kalu Ganga) | 1.55 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-06 13:14:28 | Moragaswewa (Deduru Oya) | 4.41 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:12:36 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-06 13:12:13 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:09:32 | Peradeniya (Mahaweli Ganga) | 2.67 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-06 13:09:25 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | -0.009 |  |
| 2026-12-06 13:08:33 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:07:57 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 13:07:53 | Magura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-06 13:07:23 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | -0.092 |  |
| 2026-12-06 13:06:27 | Horowpothana (Yan Oya) | 5.45 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-06 13:06:15 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | -0.242 |  |
| 2026-12-06 13:06:13 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | -0.009 |  |
| 2026-12-06 13:06:07 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 13:06:04 | Manampitiya (Mahaweli Ganga) | 4.23 | 🟡 Alert | -0.039 |  |
| 2026-12-06 13:05:47 | Padiyathalawa (Maduru Oya) | 2.80 | 🟢 Normal | 0.756 | 🔺 Rising |
| 2026-12-06 13:04:45 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:04:32 | Panadugama (Nilwala Ganga) | 4.56 | 🟢 Normal | -0.040 |  |
| 2026-12-06 13:04:27 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.009 |  |
| 2026-12-06 13:04:18 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | -0.031 |  |
| 2026-12-06 13:03:40 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:25 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-06 13:03:13 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:06 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:01 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | -0.020 |  |
| 2026-12-06 13:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.52 | 🟢 Normal | -0.187 |  |
| 2026-12-06 13:02:22 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-06 13:02:22 | Moragaswewa (Deduru Oya) | 4.41 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:02:21 | Weraganthota (Mahaweli Ganga) | 0.47 | 🟢 Normal | -0.213 |  |
| 2026-12-06 13:02:19 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:58 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 13:01:51 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:04 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:00 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-06 13:00:47 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:00:21 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-06 12:46:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.57 | 🟢 Normal | -0.187 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 13:32:36 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 13:06:04 | Manampitiya (Mahaweli Ganga) | 4.23 | 🟡 Alert | -0.039 |  |
| 2026-12-06 13:05:47 | Padiyathalawa (Maduru Oya) | 2.80 | 🟢 Normal | 0.756 | 🔺 Rising |
| 2026-12-06 13:06:27 | Horowpothana (Yan Oya) | 5.45 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-06 13:09:32 | Peradeniya (Mahaweli Ganga) | 2.67 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-06 13:07:57 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 13:29:48 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-06 13:12:36 | Putupaula (Kalu Ganga) | 0.84 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-06 13:01:00 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-06 13:01:58 | Ellagawa (Kalu Ganga) | 5.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 12:02:52 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 13:06:07 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-06 13:15:33 | Rathnapura (Kalu Ganga) | 1.55 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-06 13:08:33 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:13 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:14:28 | Moragaswewa (Deduru Oya) | 4.41 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:51 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:02:19 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:06 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:00:21 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:03:40 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:04:45 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:01:04 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:12:13 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:00:47 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-06 13:09:25 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | -0.009 |  |
| 2026-12-06 13:06:13 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | -0.009 |  |
| 2026-12-06 13:04:27 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.009 |  |
| 2026-12-06 13:03:25 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-06 13:07:53 | Magura (Kalu Ganga) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-06 13:02:22 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-06 13:03:01 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | -0.020 |  |
| 2026-12-06 13:04:18 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | -0.031 |  |
| 2026-12-06 13:04:32 | Panadugama (Nilwala Ganga) | 4.56 | 🟢 Normal | -0.040 |  |
| 2026-12-06 13:18:31 | Baddegama (Gin Ganga) | 2.21 | 🟢 Normal | -0.049 |  |
| 2026-12-06 13:07:23 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | -0.092 |  |
| 2026-12-06 13:02:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.52 | 🟢 Normal | -0.187 |  |
| 2026-12-06 13:02:21 | Weraganthota (Mahaweli Ganga) | 0.47 | 🟢 Normal | -0.213 |  |
| 2026-12-06 13:06:15 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | -0.242 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)