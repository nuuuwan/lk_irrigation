# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_21:34:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,662 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 21:34:40 | Wellawaya (Kirindi Oya) | 1.10 | 🟢 Normal | -0.023 |  |
| 2026-12-04 21:30:11 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:26:42 | Panadugama (Nilwala Ganga) | 5.19 | 🟡 Alert | 0.000 |  |
| 2026-12-04 21:19:45 | Panadugama (Nilwala Ganga) | 5.19 | 🟡 Alert | 0.000 |  |
| 2026-12-04 21:11:15 | Horowpothana (Yan Oya) | 3.64 | 🟢 Normal | -0.041 |  |
| 2026-12-04 21:10:57 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-04 21:10:25 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:09:26 | Magura (Kalu Ganga) | 4.57 | 🟡 Alert | -0.020 |  |
| 2026-12-04 21:08:23 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | -0.023 |  |
| 2026-12-04 21:07:15 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:06:40 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.278 | 🔺 Rising |
| 2026-12-04 21:06:20 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:06:17 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 21:05:55 | Moragaswewa (Deduru Oya) | 2.36 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-04 21:05:53 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:05:49 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-04 21:05:25 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:05:24 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:05:20 | Giriulla (Maha Oya) | 1.60 | 🟢 Normal | -0.022 |  |
| 2026-12-04 21:04:38 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:04:26 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:04:18 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-04 21:03:59 | Hanwella (Kelani Ganga) | 2.03 | 🟢 Normal | -0.051 |  |
| 2026-12-04 21:03:55 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-04 21:03:51 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-04 21:03:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.09 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-04 21:03:31 | Pitabeddara (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.067 |  |
| 2026-12-04 21:03:25 | Thawalama (Gin Ganga) | 2.59 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-04 21:03:12 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 21:03:11 | Dunamale (Aththanagalu Oya) | 2.33 | 🟢 Normal | -0.050 |  |
| 2026-12-04 21:03:07 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | -0.020 |  |
| 2026-12-04 21:02:10 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:02:07 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:01:46 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:01:24 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:01:20 | Yaka Wewa (Ma Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:01:06 | Peradeniya (Mahaweli Ganga) | 2.62 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-04 21:00:14 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 21:03:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.09 | 🟡 Alert | 0.011 | 🔺 Rising |
| 2026-12-04 21:26:42 | Panadugama (Nilwala Ganga) | 5.19 | 🟡 Alert | 0.000 |  |
| 2026-12-04 21:06:17 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | 0.000 |  |
| 2026-12-04 21:09:26 | Magura (Kalu Ganga) | 4.57 | 🟡 Alert | -0.020 |  |
| 2026-12-04 21:06:40 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.278 | 🔺 Rising |
| 2026-12-04 21:10:57 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-04 21:03:55 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-04 21:01:06 | Peradeniya (Mahaweli Ganga) | 2.62 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-04 21:05:49 | Manampitiya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-04 21:03:51 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-04 21:03:25 | Thawalama (Gin Ganga) | 2.59 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-04 20:15:26 | Baddegama (Gin Ganga) | 2.98 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-04 21:04:18 | Putupaula (Kalu Ganga) | 1.21 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-04 21:03:12 | Glencourse (Kelani Ganga) | 10.00 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-04 21:05:55 | Moragaswewa (Deduru Oya) | 2.36 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-04 21:01:46 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:02:07 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:01:20 | Yaka Wewa (Ma Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:10:25 | Ellagawa (Kalu Ganga) | 5.45 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:01:24 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:05:24 | Katharagama (Menik Ganga) | -0.08 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:05:53 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:30:11 | Urawa (Nilwala Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-04 21:06:20 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:02:10 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:05:25 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:04:26 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:04:38 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-04 21:00:14 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | -0.011 |  |
| 2026-12-04 21:03:07 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | -0.020 |  |
| 2026-12-04 21:05:20 | Giriulla (Maha Oya) | 1.60 | 🟢 Normal | -0.022 |  |
| 2026-12-04 21:34:40 | Wellawaya (Kirindi Oya) | 1.10 | 🟢 Normal | -0.023 |  |
| 2026-12-04 21:11:15 | Horowpothana (Yan Oya) | 3.64 | 🟢 Normal | -0.041 |  |
| 2026-12-04 21:03:11 | Dunamale (Aththanagalu Oya) | 2.33 | 🟢 Normal | -0.050 |  |
| 2026-12-04 21:03:59 | Hanwella (Kelani Ganga) | 2.03 | 🟢 Normal | -0.051 |  |
| 2026-12-04 21:03:31 | Pitabeddara (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.067 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)