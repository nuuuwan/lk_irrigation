# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_17:27:13-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,118 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Moragaswewa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Peradeniya — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 17:27:13 | Manampitiya (Mahaweli Ganga) | 5.33 | 🟠 Minor Flood | 0.034 | 🔺 Rising |
| 2026-12-08 17:10:41 | Horowpothana (Yan Oya) | 7.12 | 🟡 Alert | 0.026 | 🔺 Rising |
| 2026-12-08 17:10:13 | Pitabeddara (Nilwala Ganga) | 1.66 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 17:08:59 | Magura (Kalu Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:08:33 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-08 17:08:17 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | -0.033 |  |
| 2026-12-08 17:08:12 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 17:07:47 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.019 |  |
| 2026-12-08 17:07:43 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:07:15 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:07:11 | Galgamuwa (Mee Oya) | 4.80 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-08 17:06:56 | Urawa (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:06:56 | Thanthirimale (Malwathu Oya) | 4.05 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-08 17:06:36 | Katharagama (Menik Ganga) | 1.79 | 🟢 Normal | 0.228 | 🔺 Rising |
| 2026-12-08 17:06:35 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-08 17:06:08 | Holombuwa (Kelani Ganga) | 1.44 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-08 17:06:06 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:05:50 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 17:05:47 | Moraketiya (Walawe Ganga) | 2.10 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-08 17:05:09 | Nakkala (Kumbukkan Oya) | 2.93 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-08 17:05:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.020 |  |
| 2026-12-08 17:04:56 | Hanwella (Kelani Ganga) | 2.40 | 🟢 Normal | -0.041 |  |
| 2026-12-08 17:04:55 | Thaldena (Mahaweli Ganga) | 2.16 | 🟢 Normal | 0.462 | 🔺 Rising |
| 2026-12-08 17:04:04 | Norwood (Kelani Ganga) | 1.12 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-12-08 17:03:32 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:03:14 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:03:06 | Nawalapitiya (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-08 17:02:43 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-08 17:02:32 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-08 17:02:30 | Weraganthota (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.924 | 🔺 Rising |
| 2026-12-08 17:02:23 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:02:14 | Kuda Oya (Kirindi Oya) | 1.99 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-08 17:01:36 | Panadugama (Nilwala Ganga) | 5.07 | 🟡 Alert | -0.011 |  |
| 2026-12-08 17:01:32 | Moragaswewa (Deduru Oya) | 6.25 | 🟠 Minor Flood | 0.149 | 🔺 Rising |
| 2026-12-08 17:01:20 | Thalgahagoda (Nilwala Ganga) | 1.73 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 17:01:19 | Thanamalwila (Kirindi Oya) | 1.80 | 🟢 Normal | 0.412 | 🔺 Rising |
| 2026-12-08 17:01:14 | Siyambalanduwa (Heda Oya) | 2.91 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-08 17:01:12 | Peradeniya (Mahaweli Ganga) | 5.38 | 🟡 Alert | 0.280 | 🔺 Rising |
| 2026-12-08 17:00:34 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | 0.050 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 17:01:32 | Moragaswewa (Deduru Oya) | 6.25 | 🟠 Minor Flood | 0.149 | 🔺 Rising |
| 2026-12-08 17:27:13 | Manampitiya (Mahaweli Ganga) | 5.33 | 🟠 Minor Flood | 0.034 | 🔺 Rising |
| 2026-12-08 17:01:20 | Thalgahagoda (Nilwala Ganga) | 1.73 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 17:01:12 | Peradeniya (Mahaweli Ganga) | 5.38 | 🟡 Alert | 0.280 | 🔺 Rising |
| 2026-12-08 17:10:41 | Horowpothana (Yan Oya) | 7.12 | 🟡 Alert | 0.026 | 🔺 Rising |
| 2026-12-08 17:01:36 | Panadugama (Nilwala Ganga) | 5.07 | 🟡 Alert | -0.011 |  |
| 2026-12-08 17:02:30 | Weraganthota (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.924 | 🔺 Rising |
| 2026-12-08 17:04:55 | Thaldena (Mahaweli Ganga) | 2.16 | 🟢 Normal | 0.462 | 🔺 Rising |
| 2026-12-08 17:01:19 | Thanamalwila (Kirindi Oya) | 1.80 | 🟢 Normal | 0.412 | 🔺 Rising |
| 2026-12-08 17:01:14 | Siyambalanduwa (Heda Oya) | 2.91 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-08 17:06:36 | Katharagama (Menik Ganga) | 1.79 | 🟢 Normal | 0.228 | 🔺 Rising |
| 2026-12-08 17:02:32 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-08 17:06:35 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-08 17:04:04 | Norwood (Kelani Ganga) | 1.12 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-12-08 17:06:08 | Holombuwa (Kelani Ganga) | 1.44 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-08 17:02:43 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-08 17:07:11 | Galgamuwa (Mee Oya) | 4.80 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-08 17:03:06 | Nawalapitiya (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-08 17:06:56 | Thanthirimale (Malwathu Oya) | 4.05 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-08 17:00:34 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-08 17:05:09 | Nakkala (Kumbukkan Oya) | 2.93 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-08 17:08:33 | Thawalama (Gin Ganga) | 1.99 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-08 17:05:47 | Moraketiya (Walawe Ganga) | 2.10 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-08 17:02:14 | Kuda Oya (Kirindi Oya) | 1.99 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-08 17:05:50 | Deraniyagala (Kelani Ganga) | 0.77 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-08 17:08:12 | Glencourse (Kelani Ganga) | 10.46 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-08 17:10:13 | Pitabeddara (Nilwala Ganga) | 1.66 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 17:07:15 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:08:59 | Magura (Kalu Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:03:14 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:03:32 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:06:06 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:07:43 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:06:56 | Urawa (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:07:47 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.019 |  |
| 2026-12-08 17:05:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.020 |  |
| 2026-12-08 17:08:17 | Baddegama (Gin Ganga) | 1.90 | 🟢 Normal | -0.033 |  |
| 2026-12-08 17:04:56 | Hanwella (Kelani Ganga) | 2.40 | 🟢 Normal | -0.041 |  |
| 2026-12-08 16:07:06 | Padiyathalawa (Maduru Oya) | 3.83 | 🟢 Normal | -0.367 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)