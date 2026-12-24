# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_05:02:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,838 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 05:02:51 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:02:34 | Padiyathalawa (Maduru Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:34 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:26 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | -0.021 |  |
| 2026-12-25 05:02:05 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:56 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:53 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:41 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:00:13 | Siyambalanduwa (Heda Oya) | 3.78 | 🟢 Normal | -0.106 |  |
| 2026-12-25 05:00:12 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-25 04:57:02 | Magura (Kalu Ganga) | 2.28 | 🟢 Normal | -0.016 |  |
| 2026-12-25 04:56:41 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-25 04:54:30 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-25 04:47:46 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 04:14:44 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.028 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 04:03:31 | Nakkala (Kumbukkan Oya) | 2.84 | 🟢 Normal | 0.445 | 🔺 Rising |
| 2026-12-25 04:54:30 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-25 04:09:14 | Panadugama (Nilwala Ganga) | 3.72 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-25 04:14:44 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-25 04:01:43 | Ellagawa (Kalu Ganga) | 4.62 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-25 05:00:12 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-25 04:02:48 | Nawalapitiya (Mahaweli Ganga) | 1.06 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 04:08:35 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 04:56:41 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-25 04:01:19 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 04:03:08 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:01:41 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:02:51 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 04:03:54 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 04:07:42 | Hanwella (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 04:05:09 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:53 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 00:05:26 | Pitabeddara (Nilwala Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-25 04:47:46 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:05 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-25 04:09:56 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:34 | Padiyathalawa (Maduru Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:34 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 04:09:43 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:56 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 04:03:16 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-25 04:07:43 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-25 04:57:02 | Magura (Kalu Ganga) | 2.28 | 🟢 Normal | -0.016 |  |
| 2026-12-25 05:02:26 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | -0.021 |  |
| 2026-12-25 04:01:24 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.022 |  |
| 2026-12-25 04:02:03 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | -0.027 |  |
| 2026-12-25 04:08:42 | Thawalama (Gin Ganga) | 1.67 | 🟢 Normal | -0.027 |  |
| 2026-12-25 04:03:57 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.065 |  |
| 2026-12-25 04:04:24 | Manampitiya (Mahaweli Ganga) | 2.59 | 🟢 Normal | -0.078 |  |
| 2026-12-25 05:00:13 | Siyambalanduwa (Heda Oya) | 3.78 | 🟢 Normal | -0.106 |  |
| 2026-12-25 03:08:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.29 | 🟢 Normal | -4.390 |  |

## River Water Level Charts by Station

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)