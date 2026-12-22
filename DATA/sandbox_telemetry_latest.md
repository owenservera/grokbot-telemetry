# sandbox_telemetry_parse — 2026-12-23 00:41:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8047613 lines=17462
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7850 |
| `process_role_sample` | 7850 |
| `store_fuse_start` | 1750 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7850} |
| `chromeGpuPssKb` | {'int': 7850} |
| `chromeOtherPssKb` | {'int': 7850} |
| `chromeProcesses` | {'int': 7850} |
| `chromeProfiles` | {'int': 7850} |
| `chromeRendererMaxPssKb` | {'int': 7850} |
| `chromeRendererPssKb` | {'int': 7850} |
| `chromeRenderers` | {'int': 7850} |
| `chromeTabs` | {'int': 7850} |
| `chromeTabsProbedProfiles` | {'int': 7850} |
| `chromeUtilityPssKb` | {'int': 7850} |
| `desktopPssKb` | {'int': 7850} |
| `hostPssKb` | {'int': 7850} |
| `kind` | {'str': 7850} |
| `memAvailableKb` | {'int': 7850} |
| `memTotalKb` | {'int': 7850} |
| `otherPssKb` | {'int': 7850} |
| `processes` | {'int': 7850} |
| `pssFallbackProcesses` | {'int': 7850} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7850} |
| `boundedLogPssKb` | {'int': 7850} |
| `boxNodeOtherPssKb` | {'int': 7850} |
| `cookiePersistPssKb` | {'int': 7850} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7850} |
| `execDaemonWindowProcesses` | {'int': 7850} |
| `execDaemonWindowPssKb` | {'int': 7850} |
| `kind` | {'str': 7850} |
| `playwrightServerPssKb` | {'int': 7850} |
| `playwrightWorkerPssKb` | {'int': 7850} |
| `sandHostPssKb` | {'int': 7850} |
| `sessionSyncPssKb` | {'int': 7850} |
| `supervisorPssKb` | {'int': 7850} |
| `uaGovernorPssKb` | {'int': 7850} |
| `unrecognizedNodeProcesses` | {'int': 7850} |
| `unrecognizedNodePssKb` | {'int': 7850} |
| `webBotAuthPssKb` | {'int': 7850} |
| `windowRouterPssKb` | {'int': 7850} |
| `xfcePanelPssKb` | {'int': 7850} |
| `xvfbPssKb` | {'int': 7850} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1750} |
| `kind` | {'str': 1750} |
| `source` | {'str': 1750} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7850 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
