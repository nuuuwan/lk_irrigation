# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_17:29:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,267 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 17:29:40 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:14:45 | Baddegama (Gin Ganga) | 2.01 | 🟢 Normal | -0.050 |  |
| 2026-12-16 17:14:41 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.009 |  |
| 2026-12-16 17:12:00 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.009 |  |
| 2026-12-16 17:11:38 | Dunamale (Aththanagalu Oya) | 2.28 | 🟢 Normal | -0.020 |  |
| 2026-12-16 17:10:46 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:07:43 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:07:04 | Peradeniya (Mahaweli Ganga) | 3.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-16 17:06:47 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | -0.029 |  |
| 2026-12-16 17:06:40 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:06:38 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:06:20 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:06:02 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:05:57 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-16 17:05:47 | Panadugama (Nilwala Ganga) | 4.03 | 🟢 Normal | -0.057 |  |
| 2026-12-16 17:05:43 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:05:22 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:04:57 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:04:36 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | -0.019 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 17:05:57 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.153 | 🔺 Rising |
| 2026-12-16 16:02:06 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-16 17:02:00 | Weraganthota (Mahaweli Ganga) | -0.50 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-16 17:01:57 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-16 17:07:04 | Peradeniya (Mahaweli Ganga) | 3.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-16 17:06:20 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:06:38 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:06:56 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:04:57 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:02:13 | Ellagawa (Kalu Ganga) | 5.95 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:06:02 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:00:29 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:06:40 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:07:43 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:29:40 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 17:14:41 | Magura (Kalu Ganga) | 1.63 | 🟢 Normal | -0.009 |  |
| 2026-12-16 17:12:00 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.009 |  |
| 2026-12-16 17:05:22 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:02:43 | Thanthirimale (Malwathu Oya) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:03:30 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:02:30 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:03:47 | Putupaula (Kalu Ganga) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-16 17:00:29 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.011 |  |
| 2026-12-16 17:00:43 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-16 17:04:36 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | -0.019 |  |
| 2026-12-16 17:11:38 | Dunamale (Aththanagalu Oya) | 2.28 | 🟢 Normal | -0.020 |  |
| 2026-12-16 17:03:39 | Giriulla (Maha Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-12-16 17:05:43 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:02:39 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:01:01 | Moragaswewa (Deduru Oya) | 2.28 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:10:46 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.021 |  |
| 2026-12-16 17:06:47 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | -0.029 |  |
| 2026-12-16 17:03:32 | Hanwella (Kelani Ganga) | 2.37 | 🟢 Normal | -0.040 |  |
| 2026-12-16 17:14:45 | Baddegama (Gin Ganga) | 2.01 | 🟢 Normal | -0.050 |  |
| 2026-12-16 17:05:47 | Panadugama (Nilwala Ganga) | 4.03 | 🟢 Normal | -0.057 |  |
| 2026-12-16 17:00:13 | Manampitiya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.061 |  |
| 2026-12-16 17:03:40 | Glencourse (Kelani Ganga) | 10.28 | 🟢 Normal | -0.069 |  |
| 2026-12-16 17:03:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.55 | 🟢 Normal | -0.081 |  |
| 2026-12-16 17:01:45 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | -0.090 |  |

## River Water Level Charts by Station

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)