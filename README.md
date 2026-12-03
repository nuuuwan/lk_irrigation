# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_06:22:34-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,184 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 06:22:34 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.037 |  |
| 2026-12-03 06:16:14 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:12:11 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:11:01 | Ellagawa (Kalu Ganga) | 6.13 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-03 06:10:12 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.105 |  |
| 2026-12-03 06:08:41 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:07:45 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-03 06:07:23 | Holombuwa (Kelani Ganga) | 1.02 | 🟢 Normal | -0.019 |  |
| 2026-12-03 06:06:41 | Pitabeddara (Nilwala Ganga) | 2.44 | 🟢 Normal | -0.132 |  |
| 2026-12-03 06:06:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.86 | 🟢 Normal | 0.795 | 🔺 Rising |
| 2026-12-03 06:06:25 | Badalgama (Maha Oya) | 3.92 | 🟢 Normal | 0.224 | 🔺 Rising |
| 2026-12-03 06:06:05 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:05:39 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 06:05:22 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | -0.091 |  |
| 2026-12-03 06:04:38 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.244 | 🔺 Rising |
| 2026-12-03 06:04:29 | Magura (Kalu Ganga) | 3.88 | 🟢 Normal | -288.000 |  |
| 2026-12-03 06:04:28 | Magura (Kalu Ganga) | 3.96 | 🟢 Normal | -288.000 |  |
| 2026-12-03 06:04:27 | Wellawaya (Kirindi Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-03 06:04:23 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.015 |  |
| 2026-12-03 06:04:18 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:04:08 | Moraketiya (Walawe Ganga) | 2.15 | 🟢 Normal | -0.329 |  |
| 2026-12-03 06:03:56 | Glencourse (Kelani Ganga) | 11.09 | 🟢 Normal | -0.161 |  |
| 2026-12-03 06:03:48 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 06:03:39 | Yaka Wewa (Ma Oya) | 2.58 | 🟢 Normal | -0.628 |  |
| 2026-12-03 06:03:31 | Rathnapura (Kalu Ganga) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:03:24 | Peradeniya (Mahaweli Ganga) | 2.87 | 🟢 Normal | -0.105 |  |
| 2026-12-03 06:03:20 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:03:13 | Weraganthota (Mahaweli Ganga) | -1.80 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 06:02:58 | Rathnapura (Kalu Ganga) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:02:55 | Giriulla (Maha Oya) | 3.12 | 🟢 Normal | -0.181 |  |
| 2026-12-03 06:02:31 | Panadugama (Nilwala Ganga) | 5.28 | 🟡 Alert | -0.087 |  |
| 2026-12-03 06:02:29 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 06:02:19 | Hanwella (Kelani Ganga) | 3.52 | 🟢 Normal | -0.060 |  |
| 2026-12-03 06:02:15 | Dunamale (Aththanagalu Oya) | 3.60 | 🟡 Alert | 0.000 |  |
| 2026-12-03 06:02:11 | Horowpothana (Yan Oya) | 4.75 | 🟢 Normal | -0.030 |  |
| 2026-12-03 06:01:42 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.240 |  |
| 2026-12-03 06:01:32 | Putupaula (Kalu Ganga) | 1.11 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-03 06:01:19 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | -0.011 |  |
| 2026-12-03 06:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.011 |  |
| 2026-12-03 06:00:39 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 06:02:15 | Dunamale (Aththanagalu Oya) | 3.60 | 🟡 Alert | 0.000 |  |
| 2026-12-03 06:02:31 | Panadugama (Nilwala Ganga) | 5.28 | 🟡 Alert | -0.087 |  |
| 2026-12-03 06:06:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.86 | 🟢 Normal | 0.795 | 🔺 Rising |
| 2026-12-03 06:04:38 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.244 | 🔺 Rising |
| 2026-12-03 06:06:25 | Badalgama (Maha Oya) | 3.92 | 🟢 Normal | 0.224 | 🔺 Rising |
| 2026-12-03 06:07:45 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-03 06:02:29 | Kuda Oya (Kirindi Oya) | 1.67 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-03 06:11:01 | Ellagawa (Kalu Ganga) | 6.13 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-03 06:01:32 | Putupaula (Kalu Ganga) | 1.11 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-03 06:05:39 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 06:03:48 | Thalgahagoda (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 06:03:13 | Weraganthota (Mahaweli Ganga) | -1.80 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-03 06:16:14 | Nakkala (Kumbukkan Oya) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:00:39 | Moragaswewa (Deduru Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:12:11 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:08:41 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:03:20 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:04:18 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:03:31 | Rathnapura (Kalu Ganga) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 06:04:27 | Wellawaya (Kirindi Oya) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-03 06:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.011 |  |
| 2026-12-03 06:01:19 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | -0.011 |  |
| 2026-12-03 06:04:23 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.015 |  |
| 2026-12-03 06:07:23 | Holombuwa (Kelani Ganga) | 1.02 | 🟢 Normal | -0.019 |  |
| 2026-12-03 06:02:11 | Horowpothana (Yan Oya) | 4.75 | 🟢 Normal | -0.030 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-03 06:22:34 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.037 |  |
| 2026-12-03 06:02:19 | Hanwella (Kelani Ganga) | 3.52 | 🟢 Normal | -0.060 |  |
| 2026-12-03 06:05:22 | Deraniyagala (Kelani Ganga) | 0.66 | 🟢 Normal | -0.091 |  |
| 2026-12-03 06:03:24 | Peradeniya (Mahaweli Ganga) | 2.87 | 🟢 Normal | -0.105 |  |
| 2026-12-03 06:10:12 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.105 |  |
| 2026-12-03 06:06:41 | Pitabeddara (Nilwala Ganga) | 2.44 | 🟢 Normal | -0.132 |  |
| 2026-12-03 06:03:56 | Glencourse (Kelani Ganga) | 11.09 | 🟢 Normal | -0.161 |  |
| 2026-12-03 06:02:55 | Giriulla (Maha Oya) | 3.12 | 🟢 Normal | -0.181 |  |
| 2026-12-03 06:01:42 | Thawalama (Gin Ganga) | 2.40 | 🟢 Normal | -0.240 |  |
| 2026-12-03 06:04:08 | Moraketiya (Walawe Ganga) | 2.15 | 🟢 Normal | -0.329 |  |
| 2026-12-03 06:03:39 | Yaka Wewa (Ma Oya) | 2.58 | 🟢 Normal | -0.628 |  |
| 2026-12-03 06:04:29 | Magura (Kalu Ganga) | 3.88 | 🟢 Normal | -288.000 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)