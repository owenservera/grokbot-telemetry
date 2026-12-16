# sandbox_telemetry_parse — 2026-12-16 10:06:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3525478 lines=7705
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3437 |
| `process_role_sample` | 3437 |
| `store_fuse_start` | 821 |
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
| `chromeBrowserPssKb` | {'int': 3437} |
| `chromeGpuPssKb` | {'int': 3437} |
| `chromeOtherPssKb` | {'int': 3437} |
| `chromeProcesses` | {'int': 3437} |
| `chromeProfiles` | {'int': 3437} |
| `chromeRendererMaxPssKb` | {'int': 3437} |
| `chromeRendererPssKb` | {'int': 3437} |
| `chromeRenderers` | {'int': 3437} |
| `chromeTabs` | {'int': 3437} |
| `chromeTabsProbedProfiles` | {'int': 3437} |
| `chromeUtilityPssKb` | {'int': 3437} |
| `desktopPssKb` | {'int': 3437} |
| `hostPssKb` | {'int': 3437} |
| `kind` | {'str': 3437} |
| `memAvailableKb` | {'int': 3437} |
| `memTotalKb` | {'int': 3437} |
| `otherPssKb` | {'int': 3437} |
| `processes` | {'int': 3437} |
| `pssFallbackProcesses` | {'int': 3437} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3437} |
| `boundedLogPssKb` | {'int': 3437} |
| `boxNodeOtherPssKb` | {'int': 3437} |
| `cookiePersistPssKb` | {'int': 3437} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3437} |
| `execDaemonWindowProcesses` | {'int': 3437} |
| `execDaemonWindowPssKb` | {'int': 3437} |
| `kind` | {'str': 3437} |
| `playwrightServerPssKb` | {'int': 3437} |
| `playwrightWorkerPssKb` | {'int': 3437} |
| `sandHostPssKb` | {'int': 3437} |
| `sessionSyncPssKb` | {'int': 3437} |
| `supervisorPssKb` | {'int': 3437} |
| `uaGovernorPssKb` | {'int': 3437} |
| `unrecognizedNodeProcesses` | {'int': 3437} |
| `unrecognizedNodePssKb` | {'int': 3437} |
| `webBotAuthPssKb` | {'int': 3437} |
| `windowRouterPssKb` | {'int': 3437} |
| `xfcePanelPssKb` | {'int': 3437} |
| `xvfbPssKb` | {'int': 3437} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3437 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
