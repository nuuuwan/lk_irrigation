# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--10_21:26:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **339,030 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 21:26:13 | Horowpothana (Yan Oya) | 3.60 | 🟢 Normal | -0.142 |  |
| 2026-12-10 21:16:11 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-10 21:12:20 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.009 |  |
| 2026-12-10 21:11:59 | Panadugama (Nilwala Ganga) | 3.82 | 🟢 Normal | -0.012 |  |
| 2026-12-10 21:09:05 | Moragaswewa (Deduru Oya) | 4.35 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:07:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.032 |  |
| 2026-12-10 21:07:08 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:06:56 | Katharagama (Menik Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-10 21:06:51 | Thalgahagoda (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.018 |  |
| 2026-12-10 21:06:49 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:06:07 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:05:59 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.023 |  |
| 2026-12-10 21:05:54 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.011 |  |
| 2026-12-10 21:05:33 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 21:05:06 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 21:04:45 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:04:13 | Magura (Kalu Ganga) | 1.72 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-10 21:03:52 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:03:51 | Giriulla (Maha Oya) | 2.47 | 🟢 Normal | -0.080 |  |
| 2026-12-10 21:03:40 | Siyambalanduwa (Heda Oya) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-12-10 21:03:19 | Badalgama (Maha Oya) | 3.62 | 🟢 Normal | -0.052 |  |
| 2026-12-10 21:03:19 | Glencourse (Kelani Ganga) | 10.11 | 🟢 Normal | -0.039 |  |
| 2026-12-10 21:03:16 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:03:15 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.235 |  |
| 2026-12-10 21:03:08 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-10 21:03:05 | Moragaswewa (Deduru Oya) | 4.35 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:03:04 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.019 |  |
| 2026-12-10 21:02:51 | Dunamale (Aththanagalu Oya) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-10 21:02:45 | Hanwella (Kelani Ganga) | 1.97 | 🟢 Normal | -0.020 |  |
| 2026-12-10 21:02:24 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.053 |  |
| 2026-12-10 21:02:14 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | -0.054 |  |
| 2026-12-10 21:02:06 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 21:02:00 | Peradeniya (Mahaweli Ganga) | 3.07 | 🟢 Normal | -0.010 |  |
| 2026-12-10 21:01:56 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:01:27 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:01:26 | Manampitiya (Mahaweli Ganga) | 4.84 | 🟠 Minor Flood | -0.063 |  |
| 2026-12-10 21:01:14 | Thaldena (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-10 21:01:08 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-10 21:01:26 | Manampitiya (Mahaweli Ganga) | 4.84 | 🟠 Minor Flood | -0.063 |  |
| 2026-12-10 18:04:57 | Thanthirimale (Malwathu Oya) | 6.75 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-10 21:03:08 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-10 21:04:13 | Magura (Kalu Ganga) | 1.72 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-10 21:05:06 | Holombuwa (Kelani Ganga) | 0.97 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-10 21:02:06 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 21:05:33 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-10 21:01:27 | Wellawaya (Kirindi Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:04:45 | Nakkala (Kumbukkan Oya) | 1.88 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:09:05 | Moragaswewa (Deduru Oya) | 4.35 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:01:56 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:03:16 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:06:49 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:06:07 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:07:08 | Rathnapura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-10 21:16:11 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | -0.009 |  |
| 2026-12-10 21:12:20 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.009 |  |
| 2026-12-10 21:06:56 | Katharagama (Menik Ganga) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-10 21:02:00 | Peradeniya (Mahaweli Ganga) | 3.07 | 🟢 Normal | -0.010 |  |
| 2026-12-10 21:01:14 | Thaldena (Mahaweli Ganga) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-10 21:01:08 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-10 21:05:54 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | -0.011 |  |
| 2026-12-10 21:11:59 | Panadugama (Nilwala Ganga) | 3.82 | 🟢 Normal | -0.012 |  |
| 2026-12-10 21:06:51 | Thalgahagoda (Nilwala Ganga) | 1.16 | 🟢 Normal | -0.018 |  |
| 2026-12-10 21:03:04 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | -0.019 |  |
| 2026-12-10 21:03:40 | Siyambalanduwa (Heda Oya) | 1.36 | 🟢 Normal | -0.020 |  |
| 2026-12-10 21:02:51 | Dunamale (Aththanagalu Oya) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-10 21:02:45 | Hanwella (Kelani Ganga) | 1.97 | 🟢 Normal | -0.020 |  |
| 2026-12-10 21:05:59 | Pitabeddara (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.023 |  |
| 2026-12-10 21:07:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.032 |  |
| 2026-12-10 21:03:19 | Glencourse (Kelani Ganga) | 10.11 | 🟢 Normal | -0.039 |  |
| 2026-12-10 21:03:19 | Badalgama (Maha Oya) | 3.62 | 🟢 Normal | -0.052 |  |
| 2026-12-10 21:02:24 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.053 |  |
| 2026-12-10 21:02:14 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | -0.054 |  |
| 2026-12-10 18:06:31 | Galgamuwa (Mee Oya) | 2.40 | 🟢 Normal | -0.057 |  |
| 2026-12-10 21:03:51 | Giriulla (Maha Oya) | 2.47 | 🟢 Normal | -0.080 |  |
| 2026-12-10 21:26:13 | Horowpothana (Yan Oya) | 3.60 | 🟢 Normal | -0.142 |  |
| 2026-12-10 13:04:00 | Weraganthota (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.203 |  |
| 2026-12-10 21:03:15 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.235 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)