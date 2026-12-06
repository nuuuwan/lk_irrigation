# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_10:22:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,033 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 10:22:22 | Horowpothana (Yan Oya) | 5.15 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-06 10:20:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.67 | 🟢 Normal | -0.070 |  |
| 2026-12-06 10:17:15 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.018 |  |
| 2026-12-06 10:17:14 | Baddegama (Gin Ganga) | 2.34 | 🟢 Normal | -0.019 |  |
| 2026-12-06 10:13:33 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.035 |  |
| 2026-12-06 10:12:25 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.019 |  |
| 2026-12-06 10:10:15 | Thalgahagoda (Nilwala Ganga) | 0.91 | 🟢 Normal | -5.867 |  |
| 2026-12-06 10:09:27 | Peradeniya (Mahaweli Ganga) | 2.71 | 🟢 Normal | -0.082 |  |
| 2026-12-06 10:09:24 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:08:59 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:08:36 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.027 |  |
| 2026-12-06 10:06:49 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 10:06:22 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | -0.064 |  |
| 2026-12-06 10:06:18 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-06 10:05:35 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:05:34 | Glencourse (Kelani Ganga) | 9.82 | 🟢 Normal | -0.030 |  |
| 2026-12-06 10:05:06 | Thawalama (Gin Ganga) | 1.98 | 🟢 Normal | -0.019 |  |
| 2026-12-06 10:04:18 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-06 10:04:13 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | -5.867 |  |
| 2026-12-06 10:03:58 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 10:03:32 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:03:31 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 10:03:14 | Weraganthota (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.103 |  |
| 2026-12-06 10:03:01 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:02:57 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:02:51 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.013 |  |
| 2026-12-06 10:02:47 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-06 10:02:29 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:02:15 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:02:06 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:02:05 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-06 10:01:51 | Padiyathalawa (Maduru Oya) | 1.75 | 🟢 Normal | -0.063 |  |
| 2026-12-06 10:01:35 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:01:32 | Manampitiya (Mahaweli Ganga) | 4.25 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-06 10:01:28 | Panadugama (Nilwala Ganga) | 4.69 | 🟢 Normal | -0.042 |  |
| 2026-12-06 10:01:11 | Dunamale (Aththanagalu Oya) | 1.93 | 🟢 Normal | -0.010 |  |
| 2026-12-06 10:00:58 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 10:00:13 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 10:01:32 | Manampitiya (Mahaweli Ganga) | 4.25 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-06 10:22:22 | Horowpothana (Yan Oya) | 5.15 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-06 10:04:18 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-06 10:03:58 | Giriulla (Maha Oya) | 1.90 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 10:03:31 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-06 10:06:49 | Galgamuwa (Mee Oya) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 10:00:58 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 10:03:32 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:00:13 | Moragaswewa (Deduru Oya) | 4.40 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:02:29 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:01:35 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:02:15 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:09:24 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:03:01 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:02:06 | Badalgama (Maha Oya) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:05:35 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:08:59 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-06 10:06:18 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-06 10:02:05 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-06 10:01:11 | Dunamale (Aththanagalu Oya) | 1.93 | 🟢 Normal | -0.010 |  |
| 2026-12-06 09:06:33 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.011 |  |
| 2026-12-06 10:02:51 | Ellagawa (Kalu Ganga) | 5.03 | 🟢 Normal | -0.013 |  |
| 2026-12-06 10:17:15 | Magura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.018 |  |
| 2026-12-06 10:17:14 | Baddegama (Gin Ganga) | 2.34 | 🟢 Normal | -0.019 |  |
| 2026-12-06 10:05:06 | Thawalama (Gin Ganga) | 1.98 | 🟢 Normal | -0.019 |  |
| 2026-12-06 09:04:34 | Nakkala (Kumbukkan Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-06 10:12:25 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.019 |  |
| 2026-12-06 10:02:47 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-06 09:03:20 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.021 |  |
| 2026-12-06 10:08:36 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.027 |  |
| 2026-12-06 10:05:34 | Glencourse (Kelani Ganga) | 9.82 | 🟢 Normal | -0.030 |  |
| 2026-12-06 10:13:33 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.035 |  |
| 2026-12-06 10:01:28 | Panadugama (Nilwala Ganga) | 4.69 | 🟢 Normal | -0.042 |  |
| 2026-12-06 10:01:51 | Padiyathalawa (Maduru Oya) | 1.75 | 🟢 Normal | -0.063 |  |
| 2026-12-06 10:06:22 | Pitabeddara (Nilwala Ganga) | 1.58 | 🟢 Normal | -0.064 |  |
| 2026-12-06 10:20:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.67 | 🟢 Normal | -0.070 |  |
| 2026-12-06 10:09:27 | Peradeniya (Mahaweli Ganga) | 2.71 | 🟢 Normal | -0.082 |  |
| 2026-12-06 10:03:14 | Weraganthota (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.103 |  |
| 2026-12-06 10:10:15 | Thalgahagoda (Nilwala Ganga) | 0.91 | 🟢 Normal | -5.867 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)