# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_17:03:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,093 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Moragaswewa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Peradeniya — Alert; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **14** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 17:03:14 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:03:06 | Nawalapitiya (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-08 17:02:43 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-08 17:02:32 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-08 17:02:30 | Weraganthota (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.924 | 🔺 Rising |
| 2026-12-08 17:02:23 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | -0.106 |  |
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
| 2026-12-08 15:06:35 | Manampitiya (Mahaweli Ganga) | 5.25 | 🟠 Minor Flood | 0.067 | 🔺 Rising |
| 2026-12-08 17:01:20 | Thalgahagoda (Nilwala Ganga) | 1.73 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 17:01:12 | Peradeniya (Mahaweli Ganga) | 5.38 | 🟡 Alert | 0.280 | 🔺 Rising |
| 2026-12-08 16:02:10 | Horowpothana (Yan Oya) | 7.09 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-08 17:01:36 | Panadugama (Nilwala Ganga) | 5.07 | 🟡 Alert | -0.011 |  |
| 2026-12-08 17:02:30 | Weraganthota (Mahaweli Ganga) | 3.40 | 🟢 Normal | 0.924 | 🔺 Rising |
| 2026-12-08 17:01:19 | Thanamalwila (Kirindi Oya) | 1.80 | 🟢 Normal | 0.412 | 🔺 Rising |
| 2026-12-08 17:01:14 | Siyambalanduwa (Heda Oya) | 2.91 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-08 16:03:20 | Katharagama (Menik Ganga) | 1.55 | 🟢 Normal | 0.262 | 🔺 Rising |
| 2026-12-08 17:02:32 | Wellawaya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-08 16:01:54 | Nakkala (Kumbukkan Oya) | 2.88 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-08 17:02:43 | Giriulla (Maha Oya) | 2.90 | 🟢 Normal | 0.077 | 🔺 Rising |
| 2026-12-08 16:00:46 | Thanthirimale (Malwathu Oya) | 3.99 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2026-12-08 17:03:06 | Nawalapitiya (Mahaweli Ganga) | 1.68 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-08 16:07:32 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-08 17:00:34 | Dunamale (Aththanagalu Oya) | 2.04 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-08 16:07:17 | Holombuwa (Kelani Ganga) | 1.35 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-08 16:05:28 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-08 16:17:08 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-08 17:02:14 | Kuda Oya (Kirindi Oya) | 1.99 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-08 16:05:11 | Thaldena (Mahaweli Ganga) | 1.70 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 16:04:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-08 16:05:27 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-08 16:07:40 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 16:04:00 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 16:09:38 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 16:00:58 | Pitabeddara (Nilwala Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-08 17:03:14 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | 0.000 |  |
| 2026-12-08 14:09:51 | Moraketiya (Walawe Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-08 16:07:30 | Badalgama (Maha Oya) | 3.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 16:12:59 | Urawa (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-08 16:06:50 | Magura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-12-08 16:13:21 | Baddegama (Gin Ganga) | 1.93 | 🟢 Normal | -0.019 |  |
| 2026-12-08 16:04:04 | Glencourse (Kelani Ganga) | 10.44 | 🟢 Normal | -0.021 |  |
| 2026-12-08 16:09:59 | Galgamuwa (Mee Oya) | 4.73 | 🟢 Normal | -0.037 |  |
| 2026-12-08 16:06:27 | Hanwella (Kelani Ganga) | 2.44 | 🟢 Normal | -0.050 |  |
| 2026-12-08 17:02:23 | Nagalagam Street (Kelani Ganga) | 0.38 | 🟢 Normal | -0.106 |  |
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

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)