# sandbox_telemetry_parse — 2026-12-18 12:31:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5803391 lines=12586
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5660 |
| `process_role_sample` | 5660 |
| `store_fuse_start` | 1256 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5660} |
| `chromeGpuPssKb` | {'int': 5660} |
| `chromeOtherPssKb` | {'int': 5660} |
| `chromeProcesses` | {'int': 5660} |
| `chromeProfiles` | {'int': 5660} |
| `chromeRendererMaxPssKb` | {'int': 5660} |
| `chromeRendererPssKb` | {'int': 5660} |
| `chromeRenderers` | {'int': 5660} |
| `chromeTabs` | {'int': 5660} |
| `chromeTabsProbedProfiles` | {'int': 5660} |
| `chromeUtilityPssKb` | {'int': 5660} |
| `desktopPssKb` | {'int': 5660} |
| `hostPssKb` | {'int': 5660} |
| `kind` | {'str': 5660} |
| `memAvailableKb` | {'int': 5660} |
| `memTotalKb` | {'int': 5660} |
| `otherPssKb` | {'int': 5660} |
| `processes` | {'int': 5660} |
| `pssFallbackProcesses` | {'int': 5660} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5660} |
| `boundedLogPssKb` | {'int': 5660} |
| `boxNodeOtherPssKb` | {'int': 5660} |
| `cookiePersistPssKb` | {'int': 5660} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5660} |
| `execDaemonWindowProcesses` | {'int': 5660} |
| `execDaemonWindowPssKb` | {'int': 5660} |
| `kind` | {'str': 5660} |
| `playwrightServerPssKb` | {'int': 5660} |
| `playwrightWorkerPssKb` | {'int': 5660} |
| `sandHostPssKb` | {'int': 5660} |
| `sessionSyncPssKb` | {'int': 5660} |
| `supervisorPssKb` | {'int': 5660} |
| `uaGovernorPssKb` | {'int': 5660} |
| `unrecognizedNodeProcesses` | {'int': 5660} |
| `unrecognizedNodePssKb` | {'int': 5660} |
| `webBotAuthPssKb` | {'int': 5660} |
| `windowRouterPssKb` | {'int': 5660} |
| `xfcePanelPssKb` | {'int': 5660} |
| `xvfbPssKb` | {'int': 5660} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1256} |
| `kind` | {'str': 1256} |
| `source` | {'str': 1256} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5660 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
