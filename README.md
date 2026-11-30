# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_07:04:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,533 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **24** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 07:04:30 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:25 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:08 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:04:03 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-11-30 07:03:49 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:03:42 | Thanamalwila (Kirindi Oya) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-11-30 07:03:25 | Rathnapura (Kalu Ganga) | 2.84 | 🟢 Normal | -0.108 |  |
| 2026-11-30 07:03:23 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-11-30 07:03:13 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:52 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:43 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.030 |  |
| 2026-11-30 07:02:42 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:38 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:35 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 07:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 07:02:12 | Glencourse (Kelani Ganga) | 10.22 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 07:02:00 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:01:47 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:01:45 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-11-30 07:01:19 | Manampitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.099 |  |
| 2026-11-30 07:01:13 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:00:35 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 06:34:26 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:30:21 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 06:04:10 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.34 | 🟡 Alert | 0.518 | 🔺 Rising |
| 2026-11-30 06:07:23 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.009 | 🔺 Rising |
| 2026-11-30 06:02:46 | Panadugama (Nilwala Ganga) | 5.99 | 🟡 Alert | -0.040 |  |
| 2026-11-30 07:01:45 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-11-30 07:03:23 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-11-30 06:14:17 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-11-30 07:00:35 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 07:02:12 | Glencourse (Kelani Ganga) | 10.22 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 07:02:35 | Thaldena (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 07:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 07:04:30 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:03:13 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:01:13 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:01:47 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:03:26 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:42 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:06:07 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:25 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:12:26 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:38 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 06:02:29 | Siyambalanduwa (Heda Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:52 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:03:49 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:04:08 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:02:00 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-11-30 06:01:15 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:04:03 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-11-30 07:03:42 | Thanamalwila (Kirindi Oya) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-11-30 06:02:23 | Badalgama (Maha Oya) | 2.89 | 🟢 Normal | -0.020 |  |
| 2026-11-30 06:06:56 | Urawa (Nilwala Ganga) | 1.27 | 🟢 Normal | -0.029 |  |
| 2026-11-30 07:02:43 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.030 |  |
| 2026-11-30 06:02:41 | Moraketiya (Walawe Ganga) | 1.76 | 🟢 Normal | -0.042 |  |
| 2026-11-30 06:00:30 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.071 |  |
| 2026-11-30 06:03:44 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | -0.088 |  |
| 2026-11-30 07:01:19 | Manampitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.099 |  |
| 2026-11-30 06:06:57 | Magura (Kalu Ganga) | 2.45 | 🟢 Normal | -0.106 |  |
| 2026-11-30 07:03:25 | Rathnapura (Kalu Ganga) | 2.84 | 🟢 Normal | -0.108 |  |
| 2026-11-30 06:01:02 | Pitabeddara (Nilwala Ganga) | 2.65 | 🟢 Normal | -0.242 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)